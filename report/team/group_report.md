# Bao cao nhom -- Day 26

## 1. Thong tin nhom

- Ten nhom: helloworld
- So thanh vien: 5
- Thanh vien, MSSV, khuc frame va vai tro: xem [TEAM.md](../../TEAM.md)

## 2. Quy trinh phoi hop va hieu chinh

Nhom tien hanh hieu chinh dong thuan tren frame 0 va frame 12 trong 20 phut dau. Moi thanh vien gan doc lap 2 frame nay, sau do ca nhom dat canh nhau de so sanh.

Ket qua hieu chinh:
- Frame 0: phat hien 4 diem bat dong (so luong vat, kich thuoc Car, phan loai Pedestrian xa, occlusion)
- Frame 12: phat hien 3 diem bat dong (Van vs Truck, huong Cyclist, kich thuoc Pedestrian)
- Tong cong 7 quyet dinh duoc ghi vao `QUYET_DINH.md` truoc khi bat dau Phase 1

Cac quy uoc chinh nhom da chot:
1. Vat o khoang 35-40m can dem ky diem LiDAR, chi gan khi du 10 diem tro len
2. Xe thung kin dai duoi 6m phan loai Van, tu 6m tro len la Truck
3. Nguoi dang ngoi tren xe dap la Cyclist, nguoi dat xe dap la Pedestrian
4. Khi khong ro huong, xem frame truoc/sau de xac dinh theo huong di chuyen

## 3. So lieu bat dong truoc va sau xu ly

| Phase | So dong bat dong ban dau | So dong sau khi xu ly | Loai loi gap nhieu nhat |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 12 | 0 | Lech kich thuoc khoi (5 dong) |
| Phase 2 (`khac_biet_p2.csv`) | 8 | 0 | Thieu hoac sai gid (4 dong) |

## 4. Ba ca kho nhat

1. **Frame 12, Van vs Truck (gid 5):** Thanh vien 3 (Luong) phan loai la Truck vi xe co thung lon, thanh vien 4 (Minh) phan loai la Van vi xe ngan. Nhom do chieu dai thuc te khoang 5.2m, thung kin -> chot la Van. Ghi quyet dinh so 3 trong `QUYET_DINH.md`.

2. **Frame 18-20, Car sedan den bi che hoan toan (gid 2):** Xe sedan den bi xe tai che hoan toan o frame 18-19, hien lai o frame 20. Thanh vien 5 (Luc) dinh tao gid moi. Nhom xac nhan day la cung mot xe (cung mau, cung vi tri tuong doi) nen giu nguyen gid=2 va bat Occluded (Q) o frame 18-19.

3. **Frame 3 (goi giua nguoi 1 va 2), Car sedan trang (gid 1):** Tho ve khoi dai 4.5m, Hau ve 3.8m (lech 18%, vuot nguong 15%). Nhom xem lai ca point cloud va anh camera, chot kich thuoc 4.2m x 1.8m x 1.5m va ca hai deu chinh lai.

## 5. Tong hop dong gop

Chi tiet dong gop cua tung thanh vien nam trong [TEAM.md](../../TEAM.md) va cac bao cao ca nhan trong `report/team/`.

| STT | Ho ten | Khuc | Phan viec chinh |
|---|---|---|---|
| 1 | Tho | 0-3 | Truong nhom, ghep tep, quan ly repo |
| 2 | Hau | 3-7 | Giu guideline, ghi quyet dinh |
| 3 | Luong | 7-11 | Giu so ID, cap gid |
| 4 | Minh | 11-16 | QC, kiem cheo chat luong |
| 5 | Luc | 16-24 | Kiem huong va kich thuoc |

## 6. Neu lam lai (de xuat bo sung guideline)

1. **Bo sung quy tac phan loai Van/Truck ro hon:** Guideline hien tai chi ghi "xe thung kin cho hang" va "xe tai", nen bo sung nguong chieu dai cu the (duoi 6m la Van, tu 6m la Truck) de tranh bat dong.

2. **Them quy tac xu ly vat bi che hoan toan roi hien lai:** Guideline da noi giu nguyen Track va gid, nhung nen bo sung them cach xac nhan day la cung mot vat (so sanh mau, vi tri tuong doi, toc do uoc tinh).

3. **Quy trinh kiem cheo nen co buoc xem 3 hinh chieu bat buoc:** Nhieu loi kich thuoc va huong chi phat hien khi xem ca Top, Side va Front. De xuat them vao checklist kiem cheo: bat buoc xem ca 3 hinh chieu truoc khi xac nhan khoi dat yeu cau.
