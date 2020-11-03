# Hướng dẫn cài đặt Linux Centos 7 trên VMware.
## Bài chia sẻ: Hướng dẫn cài đặt Linux Centos 7 trên VMware.

## Centos là gì?

Centos là một hệ điều hành miễn phí được xây dựng và phát triển dựa trên hệ điều hành mã nguồn mở Linux. Centos là chữ viết tắt của “Community Enterprise Operating System”. CentOS ra mắt vào tháng 5/2004 và được phát triển dựa trên bản phân phối của Red Hat Enterprise Linux (RHEL).

Bạn muốn trải nghiệm, tìm hiểu về [hệ điều hành linux](https://tungphatcomputer.com/he-dieu-hanh-linux) nhưng lại ngại việc cài đặt hệ điều hành linux trực tiếp trên máy tính. Tùng Phát Computer sẽ hướng dẫn các bạn cách cài đặt centos 7 trên máy ảo VMware.

## Các bước cài đặt Centos 7 trên VMware.
### Chuẩn bị:

+ [Tải VMware workstation Pro 15.5](https://www.vmware.com/products/workstation-pro/workstation-pro-evaluation.html)
+ [Souce ios centos 7](www.centos.org/download/)
+ Cấu hình tối thiểu : Ổ cứng : 40 GB , RAM : 4G
+ Cấu hình khuyến cáo : Ổ cứng : 100GB , RAM : 8GB đối với 64bit.

Cài đặt VMware Wokstation

Bước 1: Mở file setup vmware vừa tải về Click chọn Next

![image](https://user-images.githubusercontent.com/69588248/97948469-42b63e00-1dc3-11eb-8518-842213b54953.png)

Bước 2: Đánh dấu check vào ô “I accept the terms in the License Agreement”, sau đó tiếp tục bấm Next

![image](https://user-images.githubusercontent.com/69588248/97948488-506bc380-1dc3-11eb-8ce0-9934fc518337.png)

Bước 3: Bước này chọn nơi mà phần mềm được lưu trữ trên máy tính của bạn, nếu không muốn thay đổi thì ta để mặc định, rồi chọn Next.

![image](https://user-images.githubusercontent.com/69588248/97948507-5e214900-1dc3-11eb-8caf-6914c028ac25.png)

Bước 4: Tiếp tục chọn Next

![image](https://user-images.githubusercontent.com/69588248/97948525-6b3e3800-1dc3-11eb-8309-5a73c24d6efb.png)

Bước 5: Đánh dấu check vào ô “Desktop” để phần mềm tạo một icon ngoài Desktop giúp bạn truy cập chương trình nhanh hơn, sau đó chọn Next.

![image](https://user-images.githubusercontent.com/69588248/97948541-785b2700-1dc3-11eb-9ea4-87239bf1df32.png)

Bước 6: Bấm chọn Install để bắt đầu tiến trình cài đặt phần mềm vào máy tính.

![image](https://user-images.githubusercontent.com/69588248/97948560-88730680-1dc3-11eb-8836-562f83319cf5.png)

Sau khi cài đặt xong, click chọn Finish để hoàn tất việc cài đặt và bạn đã có thể sử dụng phần mềm.

### Cài đặt Centos 7.

Sau khi cài đặt VMware xong chúng ta tiến hành cài đặt centos 7 như sau:

Bước 1: Khởi động máy ảo VMware > File > New Virtual Machine.

![image](https://user-images.githubusercontent.com/69588248/97948582-988ae600-1dc3-11eb-8a72-397531fadd55.png)

Bước 2: Chọn Custom > Next.

![image](https://user-images.githubusercontent.com/69588248/97948598-a5a7d500-1dc3-11eb-93a1-0b3d887ad19e.png)

Bước 3: Check vào ô I will install the operating system later. > Next

![image](https://user-images.githubusercontent.com/69588248/97948674-dab42780-1dc3-11eb-9312-1aa108427d8c.png)

Bước 4: Chọn Linux > Version: Centos 7 64-bit (ở đây, máy của mình là 64bit nên mình sẽ chọn là centos 7 64-bit).

![image](https://user-images.githubusercontent.com/69588248/97948691-e69fe980-1dc3-11eb-8c9d-2a9e8f2103fa.png)

Bước 5:  Đặt tên và chọn nơi lưu file (đây là file đĩa ảo, file này khá nặng nên lưu ở ổ đĩa nào còn trống nhiều dung lượng để tránh gặp lỗi khi cài đặt).

![image](https://user-images.githubusercontent.com/69588248/97948702-eef82480-1dc3-11eb-9c59-88af96f6dfb6.png)

Bước 6: Chọn tốc độ xử lý của máy ảo.

![image](https://user-images.githubusercontent.com/69588248/97948723-f91a2300-1dc3-11eb-9541-42e46ded153b.png)

Bước 7: Chọn RAM,  nếu ram bạn nhiều thì có thể để lên cao hơn nữa.

![image](https://user-images.githubusercontent.com/69588248/97948738-033c2180-1dc4-11eb-929d-6a39baa3f96d.png)

Bước 8: Thiết lập card mạng cho máy ảo ( bạn có thể chọn card nat hoặc bried)

![image](https://user-images.githubusercontent.com/69588248/97948757-0e8f4d00-1dc4-11eb-82eb-56daca26c32f.png)

Bước 9: Thiết lập chế độ nhập xuất

![image](https://user-images.githubusercontent.com/69588248/97948763-16e78800-1dc4-11eb-9318-79ccdadf0e1b.png)

Bước 10: Tiếp click Next

![image](https://user-images.githubusercontent.com/69588248/97948779-236be080-1dc4-11eb-8cee-166cf83cab85.png)

Bước 11: Tạo một ổ đĩa ảo mới. Chọn Create a new virtual disk > Next

![image](https://user-images.githubusercontent.com/69588248/97948788-2b2b8500-1dc4-11eb-8bdb-f9af052e298b.png)

Bước 12: Chọn dung lượng cho ổ đĩa đó, mình để mặc định là 40GB. NHỚ CHỌN Store virtual disk as a single file

![image](https://user-images.githubusercontent.com/69588248/97948800-35e61a00-1dc4-11eb-8051-baedd8c9b733.png)

Bước 13: Chọn đường dẫn lưu file ổ đĩa ảo, sau này có thể copy và chuyển qua máy tính khác mã vẫn dùng được máy ảo.

![image](https://user-images.githubusercontent.com/69588248/97948808-3e3e5500-1dc4-11eb-985a-e4f8169c3395.png)

Bước 14: Chọn Customize Hardware để kiếm tra lại các thiếp lập.

![image](https://user-images.githubusercontent.com/69588248/97948824-472f2680-1dc4-11eb-82d5-9eeed7329ba5.png)

Bước 15: New CD/DVD (IDE) > Use ISO image file và chọn đến đường dẫn file ISO centos 7 đã tải về ở trên. Sau đó ấn Close.

![image](https://user-images.githubusercontent.com/69588248/97948832-4eeecb00-1dc4-11eb-8006-9c6fcf8afe8b.png)

Bước 16: Chọn Finish

![image](https://user-images.githubusercontent.com/69588248/97948841-58783300-1dc4-11eb-8382-cebc462c44e5.png)

Bước 17: Khởi động centos bằng Power on this virtual machine

![image](https://user-images.githubusercontent.com/69588248/97948855-62019b00-1dc4-11eb-9bbb-824fc3b11d09.png)

Bước 18: Chọn Install centos 7

![image](https://user-images.githubusercontent.com/69588248/97948871-6af26c80-1dc4-11eb-9605-3eac486aa80c.png)

Bước 19: Thiết lập ngôn ngữ > Continue (english khuyến cáo).

![image](https://user-images.githubusercontent.com/69588248/97948888-734aa780-1dc4-11eb-9d14-3b263e06bbe9.png)

Bước 20: Thiết lập ngày, giờ. DATE & TIME > Done (set giờ việt nam nhé, cứ trỏ chuột vào bản đồ việt nam)

![image](https://user-images.githubusercontent.com/69588248/97948896-7ba2e280-1dc4-11eb-837a-ad9d688435bc.png)

Bước 21: Ở mục SOFTWATE SELECTION, chọn giao diện đồ hoạ (GUI) để dễ dàng thao tác:

Server with GUI > KDE > Done

![image](https://user-images.githubusercontent.com/69588248/97948906-85c4e100-1dc4-11eb-8520-ec2076c617ee.png)

Bước 22: Mục INSTALLATION DESTINATION, chọn ổ đĩa ảo 40GB mình đã tạo lúc nãy > Done

![image](https://user-images.githubusercontent.com/69588248/97948915-8f4e4900-1dc4-11eb-9b8a-d734dee13c98.png)

Bước 23: Mục NETWORK & HOST NAME, chọn ON > Done

![image](https://user-images.githubusercontent.com/69588248/97948928-98d7b100-1dc4-11eb-8a83-08c9097dd4b6.png)

Bước 24: Chọn Begin Installation

![image](https://user-images.githubusercontent.com/69588248/97948946-a4c37300-1dc4-11eb-8804-327daa47fe1c.png)

Bước 25: Thiết lập tài khoản ROOT, tài khoản này rất quan trọng nên cần phải ghi nhớ mật khẩu

![image](https://user-images.githubusercontent.com/69588248/97948957-ac831780-1dc4-11eb-8242-8e239eb8a2fe.png)

Bước 26:  Chờ máy tự động cài đặt, bạn chờ khoảng 3 đến 5 phút tuỳ vào cấu hình của máy tính. Click Reboot

![image](https://user-images.githubusercontent.com/69588248/97948971-b4db5280-1dc4-11eb-8de8-8b9a288e59cf.png)

Bước 27: Tick chọn I accept the license agreement

![image](https://user-images.githubusercontent.com/69588248/97948980-bb69ca00-1dc4-11eb-91b9-e6b84d2ea818.png)

Bước 28: Tạo tài khoản mới để đăng nhập vào hệ thống.

![image](https://user-images.githubusercontent.com/69588248/97948987-c15fab00-1dc4-11eb-92ce-5810a5d0aa1d.png)

Bước 29: Set mật khẩu cho tài khoản của bạn vừa tạo lúc nãy. LƯU Ý 2 MẬT KHẨU ROOT VÀ USER KHÁC NHAU

![image](https://user-images.githubusercontent.com/69588248/97948997-c7ee2280-1dc4-11eb-83cc-301466a45d63.png)

Bước 30: Giờ ta đã có thể chạy được Centos trên máy ảo VMware.

![image](https://user-images.githubusercontent.com/69588248/97949009-d0def400-1dc4-11eb-8a04-35a933aea3a7.png)
