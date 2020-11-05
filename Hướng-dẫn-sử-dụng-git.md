## **Các khái niệm quan trọng trong Git**

1. **Repository:** Là nơi chứa mã nguồn, tức là nơi mà chúng ta lưu trữ các file, các đoạn mã được viết ra trong suốt quá trình phát triển dự án. Có 2 loại Repository là Local Reporitory và Remote Repository.

2. **Local Repository:** Là nơi lưu trữ mã nguồn trên máy tính của lập trình viên.

3. **Remote Repository:** Là nơi lưu trữ mã nguồn trên mạng. Để có thể Remote Repository thì chúng ta cần có một máy chủ và cài Git Server lên đó. Hoặc có thể sử dụng dịch vụ miễn phí (chẳng hạn như GitHub.com, Gitlap.com...). Remote Repository là nơi lưu trữ từ xa có thể truy cập được để tải mã nguồn về hoặc đưa mã nguồn lên đó.

4. **Version (Phiên bản):** là trạng thái mã nguồn ở một thời điểm nhất định nào đó. Có thể trở lại các phiên bản trước đó của mã nguồn một cách dễ dàng.

5. **Quản lý phiên bản mã nguồn:** Git không chỉ giúp ta quản lý mã nguồn mà nó còn giúp ta quản lý cả phiên bản của mã nguồn. Tức là giúp chúng ta làm chủ được từng thay đổi của mã nguồn theo thời gian.

6. **Đồng bộ giữa các Repository:** Ngoài Repository chung(Remote Repository) thì lập trình viên còn có các Repository riêng của mình(Local Repository), do đó phải có cơ chế đồng bộ gieax các Repository này với nhau, tức là giữ cho các mã nguồn ở các Repository này giống hệt nhau. Hay nói cách khác, tất cả các Repository này là bản sao của nhau.

7. **Branch:** Là 1 nhánh được tạo ra nhằm mục đích.

8. **clone:** Nếu bạn muốn có một bản sao của dự án có sẵn mà bạn tham gia. Clone là tạo ra 1 bản sao gần như tất cả của Repository mà máy chủ đang lưu trữ. Bạn sẽ có tất cả lịch sử trên Repository và hoàn toàn có thể quay lại, undo lại bất kỳ thời điểm commit nào.

9. **push:** Lệnh Push được sử dụng để đưa nội dung từ Local Repository lên Remote Repository.

10. **Fetch:** Khi ta thực hiện Fetch, lện này sẽ truy cập vào Repository trên Server và kéo toàn bộ dữ liệu mà bạn chưa có từ Repository của Server về. Sau đó, bạn có thể tích hợp dữ liệu đó vào Branch bất kỳ nào.

11. **Pull:** Lệnh này sẽ lấy toàn bộ dữ liệu từ Repository trên Server và gộp vào branch hiện tại đang làm việc.

12. **Branch - Nhánh:** Nhánh là khái niệm rất hay trong Git, với nhánh bạn có thể tách riêng chức năng trong dự án, thử nghiệm các chức năng mới, cũng có thể khắc phục, hoàn chỉnh lỗi nào đó. Khi tạo 1 Repository sẽ có một branch chính là master, đây là branch chưa toàn bộ nguồn chính của Repository. Từ nhánh chính này bạn có thể thêm nhiều nhánh khác theo nhu cầu thực tế. Tất cả các nhánh đều được hệ thông ghi nhận lại commit trên nhánh và hoàn toàn có thể quay lại các commit nào mình muốn.

13. **Snapshot:** Cơ chế lưu trữ phiên bản của Git là sau mỗi lần thực hiện lưu trạng thái(commit) sẽ tạo ra một ảnh chụp(snapshot) lưu lại nội dung tất cả các tệp tin, thư mục tại thời điểm đó. 

## Các bước cơ bản tạo dự án trên GitHub 
1. Đi đến trang [https://github.com](https://github.com)
2. Tạo 1 Repository mới. (Remote Repository)
3. Tạo Local Repository.
4. Chuyển đến Terminal của thư mục muốn tạo Repository. Sử dụng lệnh **git init**
5. Tiếp theo sử dụng lệnh **git remote add origin 'link Reporitory trên Git'** để thực hiện việc kết nối tới Remote Repository
6. Tạo 1 file README.md trên Local Repository(mục đích nhằm viết các mô tả mục đích của dự án vào file này)
7. Đưa file README.md lên trên Git bằng câu lệnh **git add README.md**
8. Sử dụng câu lệnh **git commit -m "nội dung commit"** để lưu lại các thay đổi.
9. Sử dụng câu lệnh **git push origin master** để thực hiện đẩy các thay đổi ở Local Repository lên trên Remote Repository

***Note:*** Một số lệnh cho các chức năng khác:
1. Tạo branch: **git branch 'tên branch'**
2. Chuyển đổi branch: **git chechout 'tên branch muốn đến'**
3. Merge banch: **git merge <commit>**
4. Xóa branch: **git branch -d 'tên branch muốn xóa'**

Tài liệu bổ xung có thể xem tại: [https://backlog.com/git-tutorial/vn/stepup/stepup1_1.html](https://backlog.com/git-tutorial/vn/stepup/stepup1_1.html)
