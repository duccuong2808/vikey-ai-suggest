# Thiết kế: Vikey gợi ý chữ bằng AI, đa nền tảng

> Tài liệu thiết kế (chưa có code). Fork của [Vikey](https://github.com/tonyminibot/Vikey), giữ giấy phép GPL-3.0.

## Bối cảnh và mục tiêu

Fork này thêm vào Vikey tính năng gợi ý chữ kiểu Cotypist: chữ mờ hiện ngay tại con trỏ, nhấn Tab để nhận, chạy trên Mac và Windows. Dự án phát hành mã nguồn mở theo GPL-3.0, giống Vikey.

**Năm yêu cầu**

1. Gõ tiếng Việt kết hợp tiếng Anh, tự nhận Anh/Việt; dùng AI để thông minh hơn.
2. Chạy trên Windows và macOS, cả máy yếu lẫn máy mạnh; tự chọn cách chạy hợp với từng máy.
3. Gợi ý chữ tiếp theo như Cotypist, dựa trên lịch sử gõ và chữ đang hiện trên màn hình.
4. Độ trễ gợi ý 50–100 ms, người dùng không nhận ra.
5. Thiết kế đủ mở để sau này thêm bộ gõ khác như Nhật, Hàn, Trung.

**Vikey đã có sẵn**

| Thành phần | Hiện trạng | Dùng lại thế nào |
|---|---|---|
| Engine gõ tiếng Việt và tự nhận Anh/Việt (`Engine/`, C++) | Đúng khoảng 99,88% số từ trên bộ kiểm tra. Thêm ngữ cảnh 3 từ không cải thiện (D34); dùng mạng nơ-ron để chuyển ngôn ngữ đã bị bác (D4) | Giữ nguyên |
| Model gợi ý của bàn phím iOS (`iOS/Keyboard/SuggestLM.swift`, `SuggestNN.swift`) | N-gram Katz và LSTM nhỏ cho tiếng Việt và tiếng Anh, khoảng 65 MB, có bộ đo so với bàn phím Apple | Chuyển sang C++, làm tầng 0 |
| App Mac (`App/`) và Windows (`Windows/App/`) | Mac bắt phím bằng event tap; Windows bằng hook `WH_KEYBOARD_LL` và `SendInput` | Thêm vài điểm nối cho gợi ý |
| Danh sách loại trừ của nhật ký gõ (D12), nhớ ngôn ngữ theo app và trang web (D3) | Có trên Mac và Windows | Dùng lại cho quyền riêng tư và ngữ cảnh |
| Bộ cập nhật có chữ ký EdDSA | Có trên Mac và Windows | Dùng lại để kiểm chứng file model |

Độ chính xác tự nhận Anh/Việt đã rất cao, nên AI không được đặt vào đường xử lý phím. Phần thông minh thêm đến từ việc học theo người dùng: từ nào người dùng hay sửa ngược quyết định tự chuyển thì lần sau theo người dùng. Việc này cần một điểm nối nhỏ trong `Engine/`, nên gửi thành PR cho Vikey gốc thay vì sửa riêng.

**Phạm vi**

- Trong phạm vi: Mac và Windows; gợi ý chữ tiếng Việt và tiếng Anh; học lịch sử gõ và đọc chữ trên màn hình khi người dùng bật.
- Ngoài phạm vi: bộ gõ Nhật, Hàn, Trung (chỉ thiết kế điểm mở rộng); Linux, iOS, Android; mọi xử lý trên máy chủ.

## Kiến trúc tổng thể

Hệ thống có ba lớp: lớp nền tảng viết riêng cho từng hệ điều hành, lõi C++ dùng chung, và dịch vụ model chạy trong process riêng.

```mermaid
flowchart TB
  subgraph P["Lớp nền tảng · một bản cho Mac, một bản cho Windows"]
    keys["Bắt phím, gửi chữ<br/>Mac: event tap · Windows: hook"]
    ctx["Đọc ngữ cảnh<br/>Accessibility, UIA · OCR trên Mac"]
    ghost["Chữ gợi ý mờ<br/>Overlay tại con trỏ · Tab nhận, Esc bỏ"]
    settings["Cài đặt, riêng tư<br/>Ba công tắc · danh sách loại trừ"]
  end
  subgraph C["Lõi C++ dùng chung · Core/"]
    engine["Bộ gõ plugin<br/>Engine/ của Vikey, kèm nhận Anh/Việt"]
    coord["Điều phối gợi ý<br/>Cắt bớt, hạn 80 ms, chọn tầng, huỷ cũ"]
    tier0["Tầng 0<br/>N-gram + LSTM · dưới 5 ms, ~65 MB"]
    personal["Dữ liệu cá nhân<br/>N-gram riêng, mã hoá"]
  end
  subgraph M["Dịch vụ model · process riêng · ModelService/"]
    tier1["Tầng 1: LLM khoảng 1B<br/>Gemma 3 1B hoặc Qwen 3 1.7B, 4-bit"]
    tier2["Tầng 2: Gemma 4 E2B<br/>llama.cpp: Metal, CUDA, Vulkan"]
  end
  P -- "sự kiện phím và ngữ cảnh xuống; gợi ý trả lên" --> C
  C -- "XPC trên Mac, named pipe trên Windows" --> M
```

Hai mũi tên là hai chỗ giao tiếp giữa các lớp; tầng 0 nằm trong lõi nên không phải đi qua process model.

- **Lớp nền tảng** chỉ bắt phím, chèn chữ, đọc ngữ cảnh và vẽ chữ gợi ý. Mọi logic nằm ở lõi, nên lớp này mỏng và dễ làm lại cho hệ điều hành khác.
- **Lõi C++** chứa bộ gõ, bộ điều phối gợi ý, tầng 0 và dữ liệu cá nhân. Tầng 0 chạy ngay trong process của Vikey vì model nhỏ, được map thẳng vào bộ nhớ và trả kết quả dưới 5 ms.
- **Dịch vụ model** chạy tầng 1 và tầng 2 trong process riêng. Model vài GB có lỗi hay thiếu RAM cũng không kéo bộ gõ chết theo. Đây cũng là điều kiện bắt buộc nếu sau này dùng TSF trên Windows, vì bộ gõ TSF chạy bên trong từng app.

**Bố cục thư mục**

```
Engine/           của Vikey, giữ nguyên
Core/             mới: giao diện, bộ điều phối, tầng 0, dữ liệu cá nhân
Core/engines/vi/  lớp bọc quanh Engine/
ModelService/     mới: process chạy tầng 1 và 2, llama.cpp (MIT) dạng submodule
App/, Windows/    của Vikey, chỉ thêm vài điểm nối
```

Code mới nằm trong thư mục riêng để vẫn kéo được cập nhật từ Vikey gốc. Phần chuyển model gợi ý sang C++ có thể gửi ngược lại cho Vikey.

## Luồng dữ liệu khi gõ và độ trễ

Phím luôn vào app trong dưới 1 ms; gợi ý được tính song song trên luồng riêng và hiện trong vòng 80 ms.

```mermaid
flowchart TB
  key["Phím gõ<br/>event tap, hook"] --> eng["Engine Vikey<br/>Telex, dưới 1 ms"] --> app["Chữ vào app<br/>không chờ gợi ý"]
  eng -. song song .-> coord["Bộ điều phối<br/>chạy trên luồng riêng"]
  coord --> match{"Gõ khớp gợi ý?"}
  match -- có --> trim["Cắt bớt gợi ý<br/>không gọi model, dưới 1 ms"]
  match -- không --> ask["Hỏi các tầng<br/>tầng 0 ngay, chờ LLM tối đa 80 ms"]
  trim --> show["Hiện chữ mờ tại con trỏ<br/>Tab nhận, Esc bỏ"]
  ask --> show
```

Khi người dùng gõ đúng theo gợi ý đang hiện, phím đi nhánh "có" nên không phải gọi model.

**Bộ điều phối**

- Engine xử lý phím, gửi chữ vào app, rồi thả một sự kiện vào hàng đợi và đi tiếp. Nó không bao giờ chờ gợi ý.
- Chữ vừa gõ khớp với gợi ý đang hiện: chỉ cắt bớt phần đã gõ, không gọi model. Khi so khớp thì bỏ dấu, vì người gõ Telex thường thêm dấu ở cuối từ.
- Không khớp, hoặc vừa gõ xong một từ: huỷ yêu cầu cũ, lấy kết quả tầng 0 ngay, đồng thời gửi yêu cầu cho tầng LLM kèm hạn giờ.

**Quy tắc hiển thị**

- Chỉ hiện gợi ý khi đủ chắc chắn.
- Đến hạn 80 ms thì hiện kết quả tốt nhất đang có.
- Kết quả LLM về muộn chỉ được nối dài gợi ý đang hiện nếu khớp với nó, không bao giờ thay bằng gợi ý khác.
- Khi người dùng gõ nhanh liên tục, chỉ tầng 0 chạy. LLM chờ đến hết từ, hoặc khi người dùng dừng tay khoảng 120 ms.

**Phím chấp nhận**

- Tab nhận từng từ, phím `` ` `` (nằm trên Tab) nhận cả gợi ý, Esc bỏ gợi ý.
- Đường xử lý phím chỉ chặn ba phím này khi đang có gợi ý trên màn hình. Chữ được nhận chèn vào app bằng đường gửi chữ sẵn có của Vikey.
- Muốn gõ Tab thật khi đang có gợi ý: nhấn Esc rồi Tab; trên Mac có thêm Option+Tab.

**Giữ tầng LLM trong hạn**

- Đặt phần ít thay đổi (chỉ dẫn, chữ trên màn hình) lên đầu prompt để dùng lại KV cache của llama.cpp; mỗi lần chỉ tính phần chữ mới.
- Hiện từ đầu tiên ngay khi model sinh ra, các từ sau nối dần.

**Ngân sách độ trễ**

| Việc | Mục tiêu |
|---|---|
| Xử lý một phím | Dưới 1 ms, khoá bằng test như Vikey đang làm (D24) |
| Cắt bớt khi gõ khớp | Dưới 1 ms, cộng 1 khung hình để vẽ |
| Gợi ý mới từ tầng 0 | Dưới 5 ms |
| Gợi ý mới từ tầng LLM | Từ đầu tiên trong 80 ms ở p95; quá hạn thì dùng tầng 0 |
| Đọc ngữ cảnh ô nhập | Chạy nền, có cache và giới hạn thời gian |
| OCR màn hình | Chỉ khi đổi cửa sổ hoặc cuộn trang, chạy nền |

Gõ 60–100 từ mỗi phút nghĩa là 120–200 ms giữa hai phím, nên gợi ý trong 80 ms kịp trước phím tiếp theo. Phản hồi dưới 100 ms được cảm nhận là tức thì.

## Ngữ cảnh và quyền riêng tư

Mọi ngữ cảnh được đọc và xử lý trên máy; lịch sử gõ và chữ trên màn hình chỉ được dùng khi người dùng tự bật.

| Nguồn | Mac | Windows | Khi nào đọc | Mặc định |
|---|---|---|---|---|
| Ô nhập: khoảng 500 ký tự trước con trỏ và vị trí con trỏ | Accessibility | UI Automation | Khi chuyển ô nhập và mỗi lần gõ xong một từ | Bật cùng tính năng gợi ý |
| Chữ Vikey vừa gõ ra | Có sẵn trong engine | Có sẵn trong engine | Liên tục | Bật, dùng khi app không cho đọc ô nhập |
| Chữ trên cửa sổ | Cây Accessibility; OCR (Vision) nếu được cấp quyền Ghi màn hình | Cây UI Automation | Khi đổi cửa sổ hoặc cuộn trang | Tắt |
| Lịch sử gõ | Lưu mã hoá, khoá cất trong Keychain | Lưu mã hoá, khoá bảo vệ bằng DPAPI | Ghi mỗi khi gõ xong một từ | Tắt |
| App và trang web đang dùng | Vikey đã có | Vikey đã có | Khi đổi app | Bật |

**Cách dùng ngữ cảnh**

- Đọc ô nhập một lần, rồi tự cập nhật bằng chính những chữ Vikey gửi đi. Chỉ đọc lại khi gõ xong một từ, hoặc khi người dùng bấm chuột hay phím mũi tên. Cách này giảm số lần gọi Accessibility, vốn chậm ở một số app.
- Chữ trên màn hình chỉ nằm trong bộ nhớ, không ghi xuống đĩa. Tầng 0 nạp nó vào một bộ đếm n-gram tạm, nhờ vậy gợi ý được cả tên riêng vừa thấy. Tầng LLM nhận tối đa khoảng 300 token gần ô nhập nhất; đổi app hoặc sau vài phút thì xoá.
- Lịch sử gõ: tầng 0 trộn n-gram riêng của người dùng với n-gram chung; tầng LLM nghiêng xác suất về những từ người dùng hay dùng (`logit_bias` của llama.cpp).
- OCR của Apple Vision đọc được tiếng Việt ở chế độ chính xác (đã thử trên macOS 27.2.1, mã ngôn ngữ `vi-VT`).

**Quy tắc riêng tư bắt buộc**

- Mọi xử lý diễn ra trên máy. Mạng chỉ dùng để tải model và cập nhật app; báo cáo lỗi không chứa chữ gõ.
- Không đọc, không học ở ô mật khẩu, trình quản lý mật khẩu, và các app hay trang web bị loại trừ. Dùng lại danh sách loại trừ của nhật ký gõ (D12). Terminal mặc định tắt.
- Trước khi lưu, loại bỏ chuỗi trông giống số thẻ, số điện thoại, mã OTP, email hay khoá API.
- Lịch sử chỉ lưu số lần gặp của các cụm tối đa khoảng 5 từ, không lưu nguyên văn. Một cụm chỉ được gợi ý khi đã gặp ít nhất 2–3 lần.
- Có ba công tắc riêng: Gợi ý, Học lịch sử, Đọc màn hình. Có lệnh tạm dừng học trong app hiện tại, nút xoá dữ liệu theo từng app và nút xoá tất cả.
- Thêm một mục mới vào `DECISIONS.md` ghi rõ lưu gì và không lưu gì, vì Vikey hiện có nguyên tắc không lưu chữ người dùng gõ.

## Các tầng model, chọn tầng và xử lý lỗi

Tầng 0 luôn chạy trên mọi máy; tầng 1 và tầng 2 chỉ bật khi đo thử trên chính máy đó đạt hạn 80 ms.

| Tầng | Model | Chạy ở đâu | Thử khi | Giữ lại khi |
|---|---|---|---|---|
| 0 | N-gram và LSTM của Vikey, khoảng 65 MB | Trong process Vikey | Luôn luôn | Luôn luôn |
| 1 | LLM khoảng 1B tham số, 4-bit (Gemma 3 1B, Qwen 3 1.7B) | Process model | RAM từ 8 GB | Đo đạt 80 ms ở p95 |
| 2 | Gemma 4 E2B; E4B nếu máy rất mạnh | Process model | Apple Silicon 16 GB trở lên, hoặc có GPU rời | Đo đạt 80 ms ở p95 |

Ngưỡng RAM và GPU chỉ là điểm xuất phát, sẽ chỉnh theo số đo thực tế.

**Chọn tầng lần đầu**

1. Đọc cấu hình máy (RAM, GPU, loại chip) để lọc những tầng đáng thử, tránh tải model 3 GB về máy chỉ có 4 GB RAM.
2. Hỏi người dùng trước khi tải model, cho biết dung lượng.
3. Chạy khoảng 20 câu mẫu tiếng Việt và tiếng Anh; đo thời gian ra từ đầu tiên và lượng RAM dùng.
4. Chọn tầng cao nhất đạt 80 ms ở p95 mà vẫn để lại đủ RAM trống cho máy.

**Điều chỉnh khi chạy**

- Theo dõi độ trễ thực tế. Tầng đang dùng liên tục quá hạn thì hạ một tầng; khi máy cắm sạc và rảnh thì lặng lẽ thử nâng lại.
- Hạ tầng khi máy chạy pin, máy nóng (đo được trên Mac) hoặc thiếu RAM.
- Không gõ 10–15 phút thì giải phóng model khỏi bộ nhớ. Khi gõ lại, model được nạp ở chế độ chạy nền, trong lúc chờ thì tầng 0 lo gợi ý. Đây là cùng nguyên tắc với bàn phím iOS của Vikey (D64): không bao giờ bắt người dùng chờ nạp model.

**Xử lý lỗi**

| Sự cố | Cách xử lý |
|---|---|
| Process model bị sập | Dùng tầng 0 ngay, khởi động lại process và giãn dần khoảng chờ giữa các lần thử. Sập 3 lần trong 10 phút thì tắt tầng LLM đến lần mở app sau, kèm báo cáo lỗi không chứa chữ gõ |
| File model hỏng hoặc tải dở | Kiểm tra mã băm trong một danh sách có chữ ký, dùng lại khoá EdDSA của bộ cập nhật. Sai thì xoá và tải lại, hỗ trợ tải tiếp phần còn dở |
| Không đọc được ô nhập, hoặc đọc quá chậm | Chỉ dùng chữ Vikey đã gõ ra; đánh dấu app đó là chậm và bỏ qua việc đọc đến hết phiên |
| Không biết vị trí con trỏ | Không hiện gợi ý; ghi tên app lại để sửa sau |
| Model đề xuất từ thô tục | Lọc bằng danh sách từ cấm trước khi hiện |

**Giao tiếp với process model.** Một định dạng tin nhắn nhỏ dùng chung cho cả hai hệ điều hành, gồm mã yêu cầu, ngữ cảnh và hạn giờ. Mac dùng XPC, Windows dùng named pipe. Huỷ yêu cầu cũ bằng mã yêu cầu của nó.

## Điểm mở rộng cho bộ gõ khác

Bản này chỉ làm bộ gõ tiếng Việt; năm điểm mở rộng dưới đây cho phép thêm bộ gõ khác mà không phải viết lại lõi.

```cpp
// Bộ gõ: phím vào, chữ ra
struct EngineCaps { bool preedit; bool candidates; };  // bộ gõ cần gì

struct EngineOutput {
  int backspaces;                    // xoá bao nhiêu ký tự phía trước
  std::u32string commit;             // chữ chèn thẳng vào app
  std::u32string preedit;            // chữ tạm có gạch chân (khi caps.preedit)
  std::vector<Candidate> candidates; // bảng chọn chữ (khi caps.candidates)
};

class InputEngine {
 public:
  virtual ~InputEngine() = default;
  virtual EngineCaps caps() const = 0;
  virtual EngineOutput press(const KeyEvent&) = 0;
  virtual void reset() = 0;                        // khi đổi ô nhập hoặc bấm chuột
  virtual std::u32string currentWord() const = 0;  // chữ đang ghép dở
  virtual bool matchesPrefix(std::u32string_view typed,
                             std::u32string_view suggestion) const = 0;
};

// Model ngôn ngữ: vừa gợi ý từ tiếp theo, vừa xếp hạng ứng viên
class LanguageModel {
 public:
  virtual ~LanguageModel() = default;
  virtual std::vector<Scored> predict(const Context&, int k) = 0;
  virtual std::vector<float> score(const Context&, std::span<const Candidate>) = 0;
};
```

1. **`InputEngine`.** Tiếng Việt là lớp bọc quanh `VikeyDriver::press`. Hàm này trả về `VKEdit` (số ký tự xoá và chữ mới), nên chỉ dùng `backspaces` và `commit`; `matchesPrefix` so khớp sau khi bỏ dấu.
2. **`EngineCaps`.** Mỗi bộ gõ khai báo nó cần chữ tạm hay bảng chọn chữ. Lớp nền tảng hiện chỉ chèn trực tiếp, nên chỉ nạp bộ gõ không cần hai thứ đó.
3. **`LanguageModel` và gói ngôn ngữ.** Một model phục vụ cả gợi ý lẫn xếp hạng ứng viên, nên bộ điều phối và các tầng dùng lại được cho ngôn ngữ mới. Gói ngôn ngữ gồm từ điển, n-gram và LSTM, có phiên bản và mã băm, chỉ tải khi cần.
4. **Lớp đưa chữ vào app.** Hiện chỉ có chèn trực tiếp: xoá lùi rồi gửi chữ mới. Khung bộ gõ của hệ điều hành (InputMethodKit trên Mac, TSF trên Windows) là chỗ cắm thêm cho bộ gõ cần chữ tạm và bảng chọn.
5. **Process model riêng.** Đã có từ tầng LLM, và cũng là điều kiện để dùng TSF sau này.

Tự nhận Anh/Việt vẫn nằm trong `Engine/`; ngôn ngữ mới có thể kèm bộ nhận diện riêng trong gói của nó.

**Các bước thêm một bộ gõ mới**

1. Viết lớp `InputEngine` cho ngôn ngữ đó và khai báo `caps()`.
2. Viết `matchesPrefix` theo cách gõ của ngôn ngữ đó.
3. Tạo gói ngôn ngữ; ngôn ngữ cần chuyển đổi (như kana sang kanji) thì thêm từ điển chuyển đổi.
4. Nếu bộ gõ cần chữ tạm hoặc bảng chọn: thêm đường đưa chữ qua InputMethodKit và TSF vào lớp nền tảng.
5. Thêm bộ kiểm tra của ngôn ngữ đó vào bộ đo giả lập gõ.

## Kiểm thử

Mỗi hành vi mới được khoá bằng test như cách Vikey đang làm; bật gợi ý không được làm chậm việc xử lý phím.

**Unit test cho lõi**

- Bộ điều phối: cắt bớt gợi ý khi Telex thêm dấu sau, huỷ yêu cầu cũ, dùng tầng 0 khi quá hạn, không đổi sang gợi ý khác giữa chừng.
- Bộ chọn tầng: hạ tầng khi quá hạn, chạy pin hoặc thiếu RAM; nâng lại khi máy rảnh.
- Bộ lọc riêng tư: số thẻ, mã OTP, email không bao giờ được lưu.
- Dữ liệu cá nhân: mã hoá và giải mã đúng; xoá theo app thì mất hết dữ liệu của app đó.

**Bộ đo giả lập gõ**

- Cho văn bản chạy qua toàn bộ đường xử lý (engine, bộ điều phối, các tầng) với nhịp gõ giả lập.
- Chỉ số: số phím tiết kiệm được, tỉ lệ gợi ý được nhận, tỉ lệ gợi ý sai, độ trễ p50/p95 theo từng tầng.
- Bộ kiểm tra lấy từ nguồn khác với dữ liệu Vikey đã dùng để train (FineWeb-2, HPLT, MADLAD-400), nếu không điểm sẽ cao ảo. Có nhóm tiếng Việt, tiếng Anh và văn bản trộn Anh/Việt.

**Test hiệu năng trên máy mẫu**

| Máy mẫu | Tầng cần đo |
|---|---|
| MacBook Air M1 8 GB | 0, 1 |
| Mac Apple Silicon 16 GB | 0, 1, 2 |
| Laptop Windows chỉ có GPU tích hợp | 0, 1 |
| PC Windows có GPU rời | 0, 1, 2 |
| Máy Intel cũ, Mac hoặc Windows | 0 |

- Bật gợi ý không làm thay đổi thời gian xử lý mỗi phím so với khi tắt.
- Tầng 0 dưới 5 ms; cắt bớt gợi ý dưới 1 ms.

**Test thật trên từng nền tảng** (mở rộng các bài livetest sẵn có của Vikey)

- Chữ gợi ý hiện đúng chỗ con trỏ. Mac: TextEdit, Safari, Chrome, Word, một app Electron. Windows: Notepad, Chrome, Word, một app Electron.
- Tab, phím `` ` `` và Esc hoạt động đúng; Esc rồi Tab gõ được Tab thật.
- Ô mật khẩu và app bị loại trừ: không có gợi ý, không có dữ liệu mới trong lịch sử.
- Chữ trên màn hình không bao giờ xuất hiện trong file trên đĩa.

## Lộ trình

Làm theo năm giai đoạn; xong giai đoạn nào cũng ra được một bản dùng thật. Mỗi giai đoạn có một cổng: điều kiện phải đạt để xong giai đoạn.

| Giai đoạn | Nội dung | Cổng |
|---|---|---|
| 1 · Mac, tầng 0 | Tạo `Core/`; chuyển model gợi ý từ Swift sang C++; chữ gợi ý mờ, phím chấp nhận, đọc ô nhập | Có số đo gốc; xử lý phím không chậm đi |
| 2 · Windows, tầng 0 | Đọc ô nhập qua UI Automation; chữ gợi ý mờ trên Win32 | Livetest chạy được trên máy ảo Windows |
| 3 · Học lịch sử và đọc màn hình | Dữ liệu cá nhân mã hoá, chữ trên cửa sổ, OCR trên Mac; ba công tắc riêng tư; mục mới trong `DECISIONS.md` | Mọi test riêng tư đều qua |
| 4 · Tầng 2 (Gemma 4 E2B) | `ModelService`, llama.cpp, chọn tầng tự động; Mac trước, Windows sau | p95 ≤ 80 ms trên máy mẫu; tiết kiệm phím hơn tầng 0 |
| 5 · Tầng 1 (LLM khoảng 1B) | Gemma 3 1B hoặc Qwen 3 1.7B, 4-bit; dành cho máy tầm trung | Chỉ giữ nếu thắng tầng 0 rõ rệt trên bộ đo |

Tầng 0 đi trước vì chạy được trên mọi máy và cho số đo gốc để so với các tầng LLM. Tầng 1 để cuối vì khó chắc nhất: model khoảng 1B có thể gợi ý tiếng Việt kém hoặc chậm (xem phần Rủi ro).

## Rủi ro và việc cần đo trước

Bốn điều chưa kiểm chứng có thể làm đổi thiết kế và cần đo sớm: chất lượng tiếng Việt của LLM nhỏ, tốc độ LLM trên laptop Windows, OCR tiếng Việt trên Windows, và ảnh hưởng của UI Automation tới Chrome.

| Rủi ro | Ảnh hưởng | Cách xử lý |
|---|---|---|
| LLM khoảng 1B gợi ý tiếng Việt kém hoặc chậm | Tầng 1 không đáng giữ | Đo trên bộ giả lập trước giai đoạn 5; không thắng tầng 0 rõ rệt thì bỏ tầng 1 |
| LLM trên laptop Windows chỉ có GPU tích hợp không đạt 80 ms | Máy Windows tầm trung chỉ có tầng 0 | Đo sớm với llama.cpp; chấp nhận tầng 0 cho các máy này |
| Chưa xác nhận OCR của Windows đọc được tiếng Việt | Thiếu nguồn chữ màn hình khi UI Automation không đọc được | Dùng UI Automation; kiểm tra danh sách ngôn ngữ OCR trên máy có gói tiếng Việt |
| Đọc nội dung trang web qua UI Automation có thể khiến Chrome bật chế độ trợ năng | Trình duyệt chạy chậm hơn | Đo; giới hạn số phần tử và thời gian đọc; cho tắt theo app |
| Dữ liệu và quy trình train của Vikey nằm trong repo riêng tư `vikey-data` | Không train lại được model tầng 0 | Dùng model đã đóng gói; cần train lại thì tự dựng quy trình từ dữ liệu công khai |
| Model tải riêng có giấy phép riêng (Gemma, Qwen) | Ràng buộc khi phân phối | Không gói model vào app; ghi rõ giấy phép khi tải |
| Phím Tab xung đột với công cụ khác cũng bắt phím (TextExpander, Karabiner-Elements, Grammarly) | Tab không nhận được gợi ý | Phát hiện và cảnh báo; cho đổi phím chấp nhận trong cài đặt |

## Nguồn tham khảo

- [Vikey trên GitHub](https://github.com/tonyminibot/Vikey): mã nguồn và giấy phép GPL-3.0
- [Vikey: DECISIONS.md](https://github.com/tonyminibot/Vikey/blob/main/DECISIONS.md): các quyết định D3, D4, D12, D24, D34, D64
- [Vikey: Tools/suggest/README.md](https://github.com/tonyminibot/Vikey/blob/main/Tools/suggest/README.md): model gợi ý n-gram và LSTM, bộ đo so với bàn phím Apple
- [Vikey: iOS/Keyboard/SuggestNN.swift](https://github.com/tonyminibot/Vikey/blob/main/iOS/Keyboard/SuggestNN.swift): cách chạy LSTM trên file map vào bộ nhớ
- [Vikey: Windows/PLAN.md](https://github.com/tonyminibot/Vikey/blob/main/Windows/PLAN.md): kiến trúc bản Windows, danh sách loại trừ
- [Cotypist: quyền riêng tư](https://cotypist.app/help/privacy)
- [Cotypist: cá nhân hoá](https://cotypist.app/help/personalization)
- [Cotypist: phím tắt](https://cotypist.app/help/shortcuts)
- [Cotypist: app hỗ trợ](https://cotypist.app/compatibility)
- [Cotypist: xử lý sự cố](https://cotypist.app/help/troubleshooting)
- [Cotypist: bảng giá và danh sách model](https://cotypist.app/pricing)
- [Cotypist: press kit](https://cotypist.app/press)
- [llama.cpp: server README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md): dùng lại KV cache (`cache_prompt`), `logit_bias`
- OCR tiếng Việt của Apple Vision: kiểm tra trực tiếp `VNRecognizeTextRequest.supportedRecognitionLanguages()` trên macOS 27.2.1
