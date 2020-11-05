# HTML

Trang web cần đọc kỹ: [https://developer.mozilla.org/en-US/docs/Web/HTML/element](https://developer.mozilla.org/en-US/docs/Web/HTML/element)

## HTML là gì?

HTML là viết tắt của chữ HyperText Markup Language.

HTML được ví như là bộ xương của một giao diện website, dù nó là dành cho WordPress hay bất cứ website nào. “Bộ xương” này sẽ giúp chúng ta xác định bố cục trên mỗi website và đánh dấu lại các phần đó bằng các thẻ (tag) nhất định, sau đó nó sẽ tự xác định mỗi đối tượng được đánh dấu mang một vài trò riêng trong website.

Hypertext (siêu văn bản): là một đoạn text bất kì nhưng có chứa link đến một nguồn thông tin khác (như một đoạn văn bản khác, một địa chỉ website, hình ảnh, âm thanh…)

Ngôn ngữ đánh dấu này sẽ là cầu nối của sự giao tiếp giữa người dùng và trình duyệt, giúp trình duyệt hiểu được cách thức hiển thị trang web. 

Thẻ HTML được định nghĩa bằng một cặp từ khóa nằm giữa dấu < và dấu >, và báo cho trình duyệt biết cách thức hiển thị đoạn kí tự bên trong thẻ HTML đó.

**VD: **

- Thẻ in đậm: 
    <b>A</b>
- Thẻ in nghiêng:
    <i>A</i>
- Thẻ gạch chân    <u>: <u>A</u>

**1. Cấu trúc cây HTML cơ bản**

Cấu trúc của HTML rất đơn giản và logic, với bố cục **từ trên xuống dưới, từ trái qua phải**, với 2 phần chính là **HEAD** và **BODY**. Các website viết bằng HTML đều tuân theo cấu trúc cơ bản như sau:

- Mọi trang HTML đều phải khai báo **!DOCTYPE** (định nghĩa chuẩn văn bản) ngay từ dòng đầu tiên.
- Thẻ **<html>** cho trình duyệt biết mở đầu và kết thúc của trang HTML.
- Thẻ **<head>** chứa tiêu đề và các thông tin khai báo, các thông tin ẩn khác.
- Thẻ **<body>** sẽ hiển thị nội dung của trang web. Đây là phần thông tin mà người dùng sẽ nhìn thấy khi trình duyệt đọc các mã HTML.
- Mọi kí tự nằm giữa dấu **<!– và –>** sẽ được xem là thẻ comment và sẽ bị trình duyệt bỏ qua, không xử lý và không hiển thị.


    </style>
    <body>
        <div>TopDev tuyen dung IT hang dau.</div>
        <div class="relative">TopDev tuyen dung IT hang dau.</div>
        <div>TopDev tuyen dung IT hang dau.</div>
    </body>