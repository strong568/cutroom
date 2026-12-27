[🇬🇧 English](README.md) | **🇻🇳 Tiếng Việt**

# cutroom - Kỹ năng dựng video miễn phí cho AI Agent

Đưa cho AI agent một video thô (hoặc chỉ một file ghi âm giọng nói) và nhận lại video hoàn chỉnh sẵn sàng đăng tải: tự động cắt khoảng lặng và các từ đệm ("ờ", "à", "um"...), phát hiện và loại bỏ các đoạn nói vấp/nói lại (retakes), tự thêm punch-in zoom ở các điểm cắt cảnh (jump cuts), focus zoom vào đối tượng bạn đang nói, phụ đề chạy theo từng chữ, thẻ đồ họa động (tiêu đề, lower third, từ khóa, số liệu đếm tăng dần, các bước đánh số, chuyển chương, nút đăng ký), chèn ảnh và B-roll theo yêu cầu, chuẩn hóa âm lượng về -14 LUFS, tùy chọn nhạc nền tự giảm âm lượng (ducking) dưới giọng nói, và chuyển khung hình 9:16 cho Reels/Shorts/TikTok.

Mọi thứ chạy hoàn toàn trên máy tính của bạn: **ffmpeg + faster-whisper + Python**. Không cần API key, không tốn phí thuê bao, không tải video lên đám mây.

> Repo gốc (upstream): https://github.com/RanOutOfTokens/cutroom

## Cài đặt

**Cách dễ nhất: để AI agent tự cài.** Mở dự án của bạn trong Antigravity hoặc Claude Code và nhắn:

> Cài đặt kỹ năng cutroom từ https://github.com/strong568/cutroom vào dự án này.

Agent sẽ tự clone repository này vào đúng thư mục skills và kiểm tra xem máy bạn đã có `ffmpeg`, Python và `faster-whisper` hay chưa.

**Cài thủ công (không cần gõ lệnh):**

1. Trên trang GitHub này, bấm nút màu xanh **Code**, sau đó chọn **Download ZIP**.
2. Giải nén file vừa tải. Bạn sẽ thấy thư mục tên `cutroom-main`. **Đổi tên thư mục này thành `cutroom`.**
3. Di chuyển thư mục `cutroom` vào thư mục skills của AI agent sao cho file `SKILL.md` nằm đúng đường dẫn `.../skills/cutroom/SKILL.md`:

| AI Agent | Chỉ cho dự án hiện tại | Áp dụng cho mọi dự án |
|---|---|---|
| Google Antigravity | `<project>/.agents/skills/cutroom/` | `~/.gemini/config/skills/cutroom/` (bản cũ: `~/.gemini/antigravity/skills/cutroom/`) |
| Claude Code | `<project>/.claude/skills/cutroom/` | `~/.claude/skills/cutroom/` |

Các thư mục bắt đầu bằng dấu chấm (`.`) thường bị ẩn trên macOS và đôi khi trên Windows. Nếu không thấy `.agents` hoặc `.claude` trong dự án, hãy tự tạo mới (trên Windows: mở File Explorer → View → Show → Hidden items; trên macOS: nhấn `Cmd + Shift + .`).

**Dùng Git:**
```bash
# Cho Google Antigravity
git clone https://github.com/strong568/cutroom .agents/skills/cutroom

# Cho Claude Code
git clone https://github.com/strong568/cutroom .claude/skills/cutroom
```

**Yêu cầu môi trường:** [ffmpeg](https://ffmpeg.org/download.html), Python 3.9+ và cài gói `pip install faster-whisper`. Sau khi cài xong, khởi động lại agent (trong Antigravity, `cutroom` sẽ xuất hiện trong mục **Customizations** ở bảng điều khiển agent).

## Cách sử dụng

Đặt video của bạn vào thư mục dự án và nhắn cho agent:

> Edit `raw.mp4` với cutroom. Cắt khoảng lặng và các đoạn nói lại, thêm phụ đề, xuất bản 9:16 cho Reels.

Ở **lần chạy đầu tiên**, agent sẽ hỏi bạn 9 câu ngắn (nền tảng, kiểu phụ đề, font chữ, bố cục phụ đề, hiệu ứng cắt & zoom, nhịp cắt, ngôn ngữ, thẻ đồ họa, hình ảnh & B-roll). Bạn chỉ cần trả lời bằng mã ngắn như `"1c 2a 5b"` và agent sẽ lưu toàn bộ thành phong cách riêng của bạn vào `cutroom/style.json`. Bạn cũng có thể gửi trực tiếp 1 ảnh chụp màn hình kiểu phụ đề/thẻ đồ họa bạn thích để agent bắt chước theo. Từ các lần sau, agent sẽ không hỏi lại nữa mà áp dụng ngay phong cách đã lưu chỉ bằng 1 lệnh duy nhất, giúp dựng nhanh và tiết kiệm token. Muốn đổi phong cách mặc định, chỉ cần nói *"Từ giờ trở đi..."*.

Agent sẽ tự chạy 1 lệnh và trả lại file hoàn chỉnh, hoặc bạn có thể tự chạy trực tiếp:

```bash
python cutroom/scripts/cutroom.py raw.mp4 --aspect 9:16
```

Muốn chỉnh sửa thêm cho một video? Cứ nhắn agent (ví dụ: *"giữ lại đoạn nói lại đó"*, *"zoom vào nút bấm ở giây 0:36"*, *"cho phụ đề nhỏ lại"*). Agent sẽ sửa file `raw_cutroom/edit.json` và render lại trong vài giây mà không cần chạy nhận diện giọng nói (transcribe) lại từ đầu.

## Cấu trúc thư mục

```text
cutroom/
  SKILL.md              Hướng dẫn quy trình làm việc cho AI agent
  scripts/cutroom.py    Lệnh tổng hợp duy nhất (gọi lần lượt các script bên dưới)
  scripts/transcribe.py Video -> tách từng chữ kèm mốc thời gian, khoảng lặng, thông số video
  scripts/plan.py       Lập kế hoạch dựng -> bản gỡ băng, timeline, phụ đề (chạy tức thì)
  scripts/cards.py      Tạo thẻ đồ họa động (vẽ bằng libass trong cùng 1 pass ffmpeg)
  scripts/setup.py      Lưu phong cách mặc định của bạn (style.json)
  scripts/render.py     Render 1 pass bằng ffmpeg -> preview.mp4 / final.mp4
  fonts/                Font phụ đề đi kèm (Montserrat, giấy phép SIL Open Font License)
```

## Giấy phép

Mã nguồn script: MIT. Font Montserrat: SIL Open Font License 1.1 (xem `fonts/OFL.txt`).
