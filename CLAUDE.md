# mixready-web (repo `plugins`) – LTA

## Dự án là gì
Repo GitHub Pages `luantranltstudio-commits/plugins`, nhúng vào luantranaudio.com/mixready (Wix). Chứa trang web Mix Ready, danh mục sản phẩm (`catalog.json`), file tải về, feed tự cập nhật của app/plugin LTA (Mix Ready, LTA Hub, 2Bus, Meter, True Listen, Vocal), bản beta riêng và manual.

## Lệnh hay dùng
- Không có build: file tĩnh, GitHub Pages phục vụ từ nhánh `main`, thư mục gốc.
- Trang `index.html`, `privacy.html`, `img/` được đẩy từ `~/Projects/Mix Ready/scripts/publish-web.sh` (hook post-commit của repo Mix Ready tự gọi khi `docs/website/` đổi). Đừng sửa tay hai file này ở đây, sửa ở `docs/website/` của Mix Ready.
- Feed/bộ cài (`updates/`, `download/`, `beta/`, `manual/`) do script release của từng dự án ghi vào; chỉ chạy release khi Luân duyệt.

## Cấu trúc chính
- `index.html`, `privacy.html`, `img/`: trang Mix Ready (sinh từ Mix Ready `docs/website/`)
- `catalog.json`, `promo.json`: danh mục sản phẩm cho LTA Hub, nội dung quảng bá
- `updates/`: feed `latest.json`, `lta2bus.json`, `lta-meter.json`, `lta-truelisten.json`, `lta-vocal.json`, ... và file bản cập nhật
- `download/`: bộ cài mới nhất mỗi sản phẩm (Mac + Windows)
- `beta/`: `beta.json` + `files/` (bản beta)
- `manual/`: hướng dẫn lta-meter, lta-truelisten, lta2bus

## Luật riêng của dự án
- Repo public: không commit khoá, token, email, tên tester.
- Không push, không phát hành khi chưa được Luân duyệt. Không xoá file cũ trong `updates/` (máy cũ còn dùng).
- Mục "Có gì mới" trên web chỉ giữ 1 khối (chi tiết ở `~/Projects/Mix Ready/docs/ghi-chu-claude.md`, phần Trang Plugin).

## Compact instructions
Khi compact: giữ task đang làm, file đã sửa, lỗi còn lại, bước tiếp theo. Bỏ log và output cũ.

Trước khi làm: đọc HANDOFF.md.
