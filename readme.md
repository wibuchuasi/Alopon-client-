# Alopon Client Minecraft - Hướng dẫn cài đặt trên Linux

## Giới thiệu
Hướng dẫn này giúp bạn cài đặt và chạy **Alopon Client Minecraft** trên hệ điều hành Linux thông qua Wine.

## Yêu cầu hệ thống
- **Hệ điều hành:** Linux (Ubuntu/Debian, Fedora, Arch Linux, v.v.)
- **Wine:** Phiên bản 7.0 trở lên (khuyến nghị dùng Wine Staging)
- **Terminal:** Bất kỳ terminal nào
- **Dung lượng trống:** Ít nhất 2GB
- **Kết nối Internet:** Để tải file cài đặt

## Cài đặt Wine

### Ubuntu/Debian
```bash
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install wine wine32 wine64
```

### Fedora
```bash
sudo dnf install wine
```

### Arch Linux
```bash
sudo pacman -S wine
```

### Kiểm tra cài đặt
```bash
wine --version
```

## Hướng dẫn chạy file alopon_client_minecraft.sh

### Bước 1: Tải file
Tải file `alopon_client_minecraft.sh` về máy tính của bạn.

### Bước 2: Cấp quyền thực thi
```bash
chmod +x alopon_client_minecraft.sh
```

### Bước 3: Chạy script
```bash
./alopon_client_minecraft.sh
```

### Bước 4: Làm theo hướng dẫn trên terminal
Script sẽ tự động:
- Tạo Wine prefix tại `~/.wine_alopon`
- Cài đặt các thư viện cần thiết (dotnet48, vcrun2019, ...)
- Tải và cài đặt Alopon Client
- Tạo shortcut trên Desktop (tùy chọn)

## Cấu hình Wine tối ưu

### Tạo Wine prefix riêng
```bash
export WINEPREFIX=~/.wine_alopon
export WINEARCH=win64
```

### Cài đặt thêm gói hỗ trợ (nếu cần)
```bash
winetricks corefonts dxvk vcrun2019 dotnet48
```

### Chạy với chế độ desktop ảo
```bash
wine explorer /desktop=Alopon,1920x1080
```

## Xử lý sự cố

### Lỗi thiếu thư viện
```bash
winetricks vcrun2019 dotnet48 d3dx9
```

### Lỗi Wine không tìm thấy
```bash
sudo apt-get install --install-recommends winehq-stable
```

### Lỗi permission
```bash
sudo chmod +x alopon_client_minecraft.sh
```

### Lỗi màn hình đen
- Kiểm tra GPU và driver (khuyến nghị driver open-source)
- Chạy ở chế độ cửa sổ

### Lỗi không tạo được Wine prefix
```bash
rm -rf ~/.wine_alopon
./alopon_client_minecraft.sh
```

## Chạy game sau khi cài đặt

### Cách 1: Dùng script đã tạo
```bash
cd ~/.wine_alopon/drive_c/AloponClient
wine AloponLauncher.exe
```

### Cách 2: Dùng shortcut trên Desktop
Double-click vào shortcut

### Cách 3: Tạo alias trong .bashrc
```bash
echo 'alias alopon="WINEPREFIX=~/.wine_alopon wine ~/.wine_alopon/drive_c/AloponClient/AloponLauncher.exe"' >> ~/.bashrc
source ~/.bashrc
alopon
```

### Cách 4: Chạy trực tiếp
```bash
WINEPREFIX=~/.wine_alopon wine ~/.wine_alopon/drive_c/AloponClient/AloponLauncher.exe
```

## Mẹo tăng hiệu năng

### 1. Dùng gamemoderun
```bash
gamemoderun ./alopon_client_minecraft.sh
```

### 2. Tắt hiệu ứng desktop
- KDE: Alt+Shift+F12
- GNOME: Tắt animation trong Tweaks

### 3. Chạy ở độ phân giải thấp hơn
```bash
wine explorer /desktop=Alopon,1366x768
```

### 4. Sao lưu dữ liệu
```bash
cp -r ~/.wine_alopon ~/backup_wine_alopon
```

## Log và báo lỗi
Khi gặp lỗi, cung cấp:
- Output log khi chạy script
- Phiên bản Linux và Wine
- File log: `~/.wine_alopon/drive_c/AloponClient/error.log`

### Xem log
```bash
cat ~/.wine_alopon/drive_c/AloponClient/error.log
```

## Gỡ cài đặt

### Xóa toàn bộ Alopon Client
```bash
rm -rf ~/.wine_alopon
rm ~/Desktop/AloponClient.desktop
```

### Xóa alias (nếu đã tạo)
```bash
sed -i '/alias alopon/d' ~/.bashrc
source ~/.bashrc
```

## Câu hỏi thường gặp

**Q: Tôi có cần Wine Staging không?**  
A: Không bắt buộc nhưng khuyến nghị để có hiệu suất tốt hơn.

**Q: Script có an toàn không?**  
A: Chỉ tải từ nguồn tin cậy. Kiểm tra nội dung script trước khi chạy.

**Q: Tôi có thể cài trên 32-bit không?**  
A: Có, nhưng 64-bit được khuyến nghị.

**Q: Game bị lag, phải làm sao?**  
A: Thử tắt hiệu ứng desktop, giảm chất lượng đồ họa trong game.

## Liên hệ hỗ trợ
- **GitHub Issues:** [Tạo issue mới](https://github.com/your-repo/issues)
- **Discord:** [Link Discord Server]
- **Email:** support@aloponclient.com

## Giấy phép
Hướng dẫn này được cung cấp miễn phí. Sử dụng với mục đích cá nhân.

---
**Cập nhật lần cuối:** 26/04/2025  
**Phiên bản:** 1.0.0