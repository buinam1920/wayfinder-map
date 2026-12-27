# Bản đồ tìm đường Việt Nam, dùng không cần mạng

Dữ liệu đường bộ Việt Nam đã dựng sẵn cho phần mềm tìm đường mã nguồn mở [Valhalla](https://github.com/valhalla/valhalla),
chia theo miền. Tải ở mục [Releases](../../releases). Kho này chỉ có dữ liệu.

| Gói | Phạm vi |
|---|---|
| `mien-nam` | Từ Đà Lạt, Nha Trang trở vào |
| `mien-trung` | Từ Buôn Ma Thuột, Tuy Hòa tới Đồng Hới |
| `mien-bac` | Từ Hà Tĩnh trở ra |

Tệp `.wmap` là tệp tar nén xz, bên trong là các ô bản đồ `.gph` của Valhalla 3.9. Các gói cùng ngày bung chung vào một thư mục
thì dùng được cho cả nước. Không trộn các gói khác ngày.

**Chỉ để tham khảo.** Dữ liệu có chỗ thiếu hoặc cũ, nhất là biển cấm và đường một chiều. Luôn theo biển báo ngoài đường.

## Giấy phép

Dữ liệu © những người đóng góp cho [OpenStreetMap](https://www.openstreetmap.org/copyright), giấy phép
[Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Đây là dữ liệu phái sinh nên cũng theo giấy phép đó:
dùng thì ghi nguồn, sửa rồi phát hành thì giữ cùng giấy phép.

- Bản gốc: phần Việt Nam của [Geofabrik](https://download.geofabrik.de/asia/vietnam.html).
- Tốc độ trung bình: [OpenStreetMapSpeeds](https://github.com/OpenStreetMapSpeeds/schema) (MIT).
- Dựng bằng `valhalla_build_admins` và `valhalla_build_tiles` của pyvalhalla 3.9.3, rồi chia theo vĩ độ.
