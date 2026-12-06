# Soát chốt không điều kiện — Chương 84 (185 mục)

Đây là việc SOÁT DỮ LIỆU LUẬT theo ADR-0004 (bản chất hàng → Quy tắc 1 chọn nhóm 4 số → Quy tắc 6 xuống 6 rồi 8 số, chỉ so cùng cấp; bậc nào thiếu dữ kiện thì DỪNG HỎI ở bậc đó) và ADR-0005 (repo số hoá luật cho LLM đọc, không đoán thay).

Mỗi mục là một tên thị trường đang được CHỐT THẲNG mã 8 số mà không kèm điều kiện. Câu hỏi duy nhất:
**CHỈ từ `ten` + `moTa` (không suy thêm), ở từng bậc 4 → 6 → 8, dữ kiện mà dòng được chọn đòi hỏi so với các dòng anh em cùng cấp đã có đủ chưa?**
- Đủ ở cả ba bậc → `GIU`, kèm `chuTrongTen` (chữ nguyên văn trong tên/mô tả xác lập dữ kiện) và `trich`.
- Bậc đầu tiên thiếu dữ kiện → `CAN_DIEU_KIEN`, `bacDung` = bậc đó, `duKienThieu` = đúng dữ kiện còn thiếu, `anhEm` = các dòng cùng cấp còn khả dĩ.
- Chữ luật cho thấy dòng đã chọn sai hẳn (không chỉ thiếu dữ kiện) → `SAI_NHOM`, `bacDung` = bậc sai.

CẤM: đoán theo thói quen thị trường ("thường là…"), tra web, dùng hiểu biết ngoài gói. Không có câu luật để dựa thì ghi lý do và để `CAN_DIEU_KIEN`. "Loại khác" chỉ đúng khi hàng KHÔNG thoả điều kiện các dòng anh em — mô tả không nói thì là thiếu dữ kiện.

## Đầu vào `dau-vao/phan-N.json`
- `nguoiDoc`, `phanBien`: dòng mô hình được giao cho phần này (người đọc luôn khác cả hai dòng A/B đã chốt mục).
- `muc[]`: `id`, `ten`, `moTa`, `chot` {`ma`, `vet` (vết chọn cũ), `kiemCheo` {A, B}}, `goi` {bac4, bac6, bac8 → khoá trong `goi`}, `dong6` (mọi phân nhóm 6 số của nhóm), `dong8` (mọi dòng dưới phân nhóm 6 số đã chọn).
- `goi{}`: gói luật dựng bằng `goi_bac` của hs-code-api (origin/main 7d6d8749f, gói đủ bậc 4). Mỗi câu có `id`; trích phải lấy nguyên văn từ câu có id đó.
- KHÔNG cần đọc `may/` (dữ liệu cho cổng máy).

## Đầu ra — mỗi mục một dòng JSON
- Người đọc: `ket-qua/phan-N.jsonl`: `{"id","ketLuan":"GIU"|"CAN_DIEU_KIEN"|"SAI_NHOM","bacDung":4|6|8|null,"duKienThieu","anhEm":["bieu:…"],"trich":[{"id","cau"}],"chuTrongTen":["…"],"lyDo","nguoiDoc":"gemini-4-<dòng>"}`
- Phản biện (dòng khác người đọc): chép nguyên từng dòng của người đọc vào `phan-bien/phan-N.jsonl`, thêm `phanBien` {`nguoiPhanBien`, `ketLuan`: GIU|SUA, `lyDo`, `sua` {ketLuan, bacDung, duKienThieu, anhEm, trich, chuTrongTen, lyDo — chỉ khi SUA}}. Soát CẢ mục GIU: lỗi hay nằm ở chỗ giữ sai.
- Chốt (người đọc): chép phan-bien vào `chot/phan-N.jsonl`, mục SUA thêm `chotNguoiDoc` {`nguoiChot` = dòng người đọc, `dongYPhanBien` true|false, `lyDo`}.
- Ghi tệp bằng công cụ tạo/sửa tệp của Studio, KHÔNG shell/node fs. Mỗi lượt ≤ 60 mục, xong là đẩy GitHub. Cuối ghi HẾT HÀNG CHỜ kèm số GIU / CAN_DIEU_KIEN theo bậc / SAI_NHOM.

Cổng máy (chạy ở máy chủ): `node kiem.mjs N [--vai doc|pb|chot]`, `node kiem.mjs --tu-thu`. Đòi: đủ mục, không trùng; trich là chuỗi con nguyên văn của câu có id đó trong gói; anhEm thuộc gói và đúng cấp/cùng cha với bacDung; CAN_DIEU_KIEN có bacDung + duKienThieu + ≥1 anhEm; GIU có chuTrongTen nằm trong tên/mô tả; nguoiDoc khác dòng A/B.
