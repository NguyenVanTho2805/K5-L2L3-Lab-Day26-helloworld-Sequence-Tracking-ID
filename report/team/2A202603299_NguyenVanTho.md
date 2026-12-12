# Bao cao ca nhan -- NguyenVanTho-2A202603299

## 1. Thong tin thanh vien

- Ho ten: Nguyen Van Tho
- MSSV: 2A202603299
- Email: tho7k7k123a@gmail.com
- STT trong nhom (khop `1.json`): 1
- Khuc phu trach (frame): 0-3
- Vai tro trong nhom: Truong nhom

## 2. Phan viec phu trach

Truong nhom chiu trach nhiem fork repo, phan cong thanh vien, quan ly tien do, chay lenh ghep tep (`tools/ghep.py`) cho ca Phase 1 va Phase 2, va dam bao toan bo tep duoc commit dung cau truc truoc deadline.

## 3. Dong gop cu the

- **Hieu chinh (frame 0 va 12):** Gan doc lap frame 0 va frame 12. Phat hien Car sedan trang o frame 0 chi thay mot phan, de xuat gan va uoc luong kich thuoc tu frame 1-2. Thong nhat voi Hau ve kich thuoc khoi tai frame 3 (goi).
- **Phase 1 (cuboid):** Gan cuboid cho tat ca vat trong khuc frame 0-3 (4 frame). Tong cong gan khoang 20 khoi (5 vat x 4 frame, mot so vat khong co mat tat ca frame). Chu y dat day khoi cham mat duong va kiem tra 3 hinh chieu.
- **Kiem cheo & sua loi:** Kiem khuc cua Hau (frame 3-7). Phat hien 2 loi: Truck (gid 6) huong mui khoi lech 20 do va Cyclist (gid 8) thieu khoi o frame 7. Da ghi vao KIEM_CHEO.md va Hau da sua.
- **Phase 2 (tracking & gid):** Merge cuboid thanh Track trong khuc 0-3, cap gid 1-5 cho cac vat xuat hien dau tien. Dien gid cho tat ca khoi ke ca Shape 1-frame o frame goi.

## 4. Bang chung

- Ban goc ca nhan: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Ban sau sua: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhan khac: Ghep tep Phase 1 va Phase 2, quan ly repo, dien `QUYET_DINH.md` (quyet dinh so 6, 8)

## 5. Tu danh gia va bai hoc rut ra

Khuc frame 0-3 ngan (4 frame) nhung la khuc dau nen phai cap gid cho nhieu vat nhat. Bai hoc lon nhat la can thong nhat kich thuoc khoi tu dau (buoc hieu chinh) de giam bat dong khi ghep. Phat hien rang viec xem 3 hinh chieu (Top, Side, Front) truoc khi chuyen sang khoi khac giup giam loi dang ke. Lan sau se de xuat nhom lam buoc hieu chinh ky hon, gan them 1-2 frame ben canh frame 0 va 12 de tang do tin cay.
