# HTML

Trang web cần đọc kỹ: [https://developer.mozilla.org/en-US/docs/Web/HTML/element](https://developer.mozilla.org/en-US/docs/Web/HTML/element)

## HTML là gì?

HTML là viết tắt của chữ HyperText Markup Language.

HTML được ví như là bộ xương của một giao diện website, dù nó là dành cho WordPress hay bất cứ website nào. “Bộ xương” này sẽ giúp chúng ta xác định bố cục trên mỗi website và đánh dấu lại các phần đó bằng các thẻ (tag) nhất định, sau đó nó sẽ tự xác định mỗi đối tượng được đánh dấu mang một vài trò riêng trong website.

Hypertext (siêu văn bản): là một đoạn text bất kì nhưng có chứa link đến một nguồn thông tin khác (như một đoạn văn bản khác, một địa chỉ website, hình ảnh, âm thanh…)

Ngôn ngữ đánh dấu này sẽ là cầu nối của sự giao tiếp giữa người dùng và trình duyệt, giúp trình duyệt hiểu được cách thức hiển thị trang web. 

Thẻ HTML được định nghĩa bằng một cặp từ khóa nằm giữa dấu < và dấu >, và báo cho trình duyệt biết cách thức hiển thị đoạn kí tự bên trong thẻ HTML đó.

**VD: **

- **Thẻ in đậm:**
    < b >A< /b >
- *Thẻ in nghiêng:*
    < i >A< /i >
- <u>Thẻ gạch chân:</u>
    < u >A< /u>

**1. Cấu trúc cây HTML cơ bản**

Cấu trúc của HTML rất đơn giản và logic, với bố cục **từ trên xuống dưới, từ trái qua phải**, với 2 phần chính là **HEAD** và **BODY**. Các website viết bằng HTML đều tuân theo cấu trúc cơ bản như sau:

- Mọi trang HTML đều phải khai báo **!DOCTYPE** (định nghĩa chuẩn văn bản) ngay từ dòng đầu tiên.
- Thẻ **< html >** cho trình duyệt biết mở đầu và kết thúc của trang HTML.
- Thẻ **< head >** chứa tiêu đề và các thông tin khai báo, các thông tin ẩn khác.
- Thẻ **< body >** sẽ hiển thị nội dung của trang web. Đây là phần thông tin mà người dùng sẽ nhìn thấy khi trình duyệt đọc các mã HTML.
- Mọi kí tự nằm giữa dấu **<!– và –>** sẽ được xem là thẻ comment và sẽ bị trình duyệt bỏ qua, không xử lý và không hiển thị.

**2. Pro tips**
- Luôn đóng thẻ sau khi đã mở. Điều này giúp hạn chế lỗi bất ngờ khi hiển thị trên trình duyệt.
- Một số thẻ không có thẻ đóng, như thẻ <br>, thẻ <img>, <input>,…..
- Cẩn thận gặp lỗi khi đóng thẻ, mở thẻ trong trường hợp có nhiều thẻ lồng nhau: < p >< h1 >Tiêu đề< /p >< /h1 >

**3. Các tag HTML cần biết cho blogger:**
- **Đề mục:** Có 6 loại đề mục tất cả với mức độ nhấn mạnh giảm dần từ < h1 > đến < h6 >. 

< h1 >Tiêu đề bài viết< /h1 >

< h2 >Phần 1< /h2 >

< h3 >Chương 1.1< /h3 >

< h4 >Tiểu mục 1.1.1< /h4 >

< h5 >Đề mục 1.1.1.1< /h5 >

< h6 >Đề mục con 1.1.1.1.1< /h6 >

- **Định dạng Text**

< b >Tô đậm< /b >

< i >In nghiêng< /i >

< strong >Tô đậm theo chuẩn web ngữ nghĩa< /strong >

< em >In nghiêm theo chuẩn web ngữ nghĩa< /em >

- **Phân đoạn**
< !-- Comment: thẻ p dùng để đánh dấu đoạn văn,
tách riêng với những đoạn text bình thường-- >
< p >Đoạn văn bản< /p > 
 
< !-- Comment: br là thẻ đơn, nên bạn không cần thẻ đóng -- >
Xuống dòng với < br >
 
< !-- Comment: trích dẫn từ nguồn khác -- >
< blockquote >"Tôi chuẩn man" ~ Cao Thái Sơn< /blockquote >

- **Danh sách:** có 2 loại là danh sách có đánh số thứ tự < ol > và danh sách không đánh số thứ tự < ul >. Bên trong các thẻ danh sách này, các phần tử được đánh dấu với thẻ < li >.

< !-- Comment: Danh sách có sắp xếp thứ tự -- >
< ol >
        < li >Phần tử 1< /li >
        < li >Phần tử 2< /li >
< /ol >
< !-- Comment: Danh sách không sắp xếp thứ tự -- >
< ul >
        < li >Phần tử 1< /li >
        < li >Phần tử 2< /li >
< /ul >

