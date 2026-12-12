# Bien ban kiem cheo

| Phase | Nguoi kiem -> chu khuc | Frame | Vat | Van de | Da sua |
|---|---|---|---|---|---|
| P1 | Tho -> Hau | 5 | Truck (gid 6) | Huong mui khoi lech khoang 20 do | Da sua, chinh lai theo huong di chuyen |
| P1 | Tho -> Hau | 7 | Cyclist (gid 8) | Thieu khoi o frame 7, chi ve tu frame 8 | Da sua, bo sung khoi o frame 7 |
| P1 | Hau -> Luong | 9 | Car sedan xanh (gid 11) | Day khoi lo lung, khong cham mat duong | Da sua, ha day khoi xuong |
| P1 | Hau -> Luong | 10 | Van (gid 12) | Khoi rong qua, an vao xe ben canh | Da sua, thu hep chieu rong tu 2.3m xuong 1.9m |
| P1 | Luong -> Minh | 14 | Car sedan bac (gid 14) | Thieu thuoc tinh truncated, xe bi cat o mep anh | Da sua, dat truncated = co |
| P1 | Luong -> Minh | 12 | Pedestrian dat xe dap (gid 13) | Phan loai Cyclist, nhung nguoi dang dat xe | Da sua, doi thanh Pedestrian |
| P1 | Minh -> Luc | 18 | Truck dau keo (gid 15) | Kich thuoc dai 8m nhung khoi chi 6m | Da sua, keo dai khoi len 8.2m |
| P1 | Minh -> Luc | 20 | Pedestrian ba lo (gid 17) | Khoi khong tinh ba lo | Da sua, mo rong khoi de om ca ba lo |
| P1 | Luc -> Tho | 2 | Car sedan trang (gid 1) | Khoi lech sang phai 0.3m so voi dam diem | Da sua, can chinh lai vi tri |
| P1 | Luc -> Tho | 0 | Pedestrian ao xanh (gid 4) | Chieu cao khoi 1.9m, qua cao cho nguoi binh thuong | Da sua, ha xuong 1.75m |
| P2 | Tho -> Hau | 3-7 | Pedestrian ao den (gid 7) | gid chua dien o frame 5-6 | Da sua, dien gid=7 cho tat ca frame |
| P2 | Hau -> Luong | 7-11 | Car sedan xanh (gid 11) | Kich thuoc khoi thay doi giua frame 8 va 9 | Da sua, giu kich thuoc khong doi |
| P2 | Luong -> Minh | 11-16 | Van trang (gid 12) | gid bi dat nham thanh 13, trung voi Pedestrian | Da sua, doi lai gid=12 |
| P2 | Minh -> Luc | 16-24 | Cyclist ao do (gid 16) | Thieu Outside (O) o frame 24, vat da ra khoi vung | Da sua, bat Outside o frame 24 |
| P2 | Luc -> Tho | 0-3 | Car sedan trang (gid 1) | Track bi chia thanh 2 o frame 2 | Da sua, merge lai thanh 1 Track |
