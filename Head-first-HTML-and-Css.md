# HTML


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

**1. Cấu trúc cây HTML cơ bản:**

Cấu trúc của HTML rất đơn giản và logic, với bố cục **từ trên xuống dưới, từ trái qua phải**, với 2 phần chính là **HEAD** và **BODY**. Các website viết bằng HTML đều tuân theo cấu trúc cơ bản như sau:

- Mọi trang HTML đều phải khai báo ```<!DOCTYPE html>``` (định nghĩa chuẩn văn bản) ngay từ dòng đầu tiên.
- Thẻ ```<html>``` cho trình duyệt biết mở đầu và kết thúc của trang HTML.
- Thẻ ```<head>``` chứa tiêu đề và các thông tin khai báo, các thông tin ẩn khác.
- Thẻ ```<body>``` sẽ hiển thị nội dung của trang web. Đây là phần thông tin mà người dùng sẽ nhìn thấy khi trình duyệt đọc các mã HTML.
- Mọi kí tự nằm giữa dấu ```<!– và –>``` sẽ được xem là thẻ comment và sẽ bị trình duyệt bỏ qua, không xử lý và không hiển thị.

**2. Pro tips:**
- Luôn đóng thẻ sau khi đã mở. Điều này giúp hạn chế lỗi bất ngờ khi hiển thị trên trình duyệt.
- Một số thẻ không có thẻ đóng, như thẻ ```<br>```, thẻ ```<img>```, ```<input>```,…..
- Cẩn thận gặp lỗi khi đóng thẻ, mở thẻ trong trường hợp có nhiều thẻ lồng nhau: < p >< h1 >Tiêu đề< /p >< /h1 >

**3. Các tag HTML cần biết cho blogger:**
- **Đề mục:** Có 6 loại đề mục tất cả với mức độ nhấn mạnh giảm dần từ ```<h1>``` đến ```<h6>```. 

```
<h1>Tiêu đề bài viết</h1>
<h2>Phần 1</h2>
<h3>Chương 1.1</h3>
<h4>Tiểu mục 1.1.1</h4>
<h5>Đề mục 1.1.1.1</h5>
<h6>Đề mục con 1.1.1.1.1</h6>
```
- **Định dạng Text:**
```
< b >Tô đậm< /b >

< i >In nghiêng< /i >

< strong >Tô đậm theo chuẩn web ngữ nghĩa< /strong >

< em >In nghiêm theo chuẩn web ngữ nghĩa< /em >

- **Phân đoạn:**
```<!-- Comment: thẻ p dùng để đánh dấu đoạn văn,
tách riêng với những đoạn text bình thường-->
<p>Đoạn văn bản</p> 
 
<!-- Comment: br là thẻ đơn, nên bạn không cần thẻ đóng -->
Xuống dòng với <br>
 
<!-- Comment: trích dẫn từ nguồn khác -->
<blockquote>"Tôi chuẩn man" ~ Cao Thái Sơn</blockquote>
```

- **Danh sách:** có 2 loại là danh sách có đánh số thứ tự < ol > và danh sách không đánh số thứ tự < ul >. Bên trong các thẻ danh sách này, các phần tử được đánh dấu với thẻ ```<li>```.

```<!-- Comment: Danh sách có sắp xếp thứ tự -->
<ol>
        <li>Phần tử 1</li>
        <li>Phần tử 2</li>
</ol>
<!-- Comment: Danh sách không sắp xếp thứ tự -->
<ul>
        <li>Phần tử 1</li>
        <li>Phần tử 2</li>
</ul>
```
- **Liên kết:**

```<a href="địa chỉ liên kết">Đây là một liên kết</a>```
```<a href="địa chỉ liên kết" target="_blank">Liên kết này sẽ mở ở cửa sổ mới</a>```

- *Ảnh:**

```<img src="đường dẫn đến ảnh" alt="chú thích cho ảnh"/>```

Bổ xung các thẻ có thể tìm hiểu thêm tại: [https://developer.mozilla.org/en-US/docs/Web/HTML/element](https://developer.mozilla.org/en-US/docs/Web/HTML/element)

## Quy tắc viết HTML
1. Phần ẩn của web: 
- Khai báo ```<!DOCTYPE html>```
- Khi báo ```<html lang="en"></html>```
- Titler: Hiển thị tên, tiêu đề của web
- meta: ```<meta charset="utf-8"/>``` (dùng để soạn thảo văn bản tiếng việt)
- meta: ```<meta name="description" conten="Học HTML cơ bản" />```
- meta: ```<meta name="author" content="Hùng Ký" />```
- meta: ```<meta name="keywork" content="Học html/html cơ bản" />```

Các thẻ meta có thể xem thêm tại: [https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta)

2. Phần hiển thị của web
- body: Chứa toàn bộ nội dung văn bản của web
- hình ảnh: ```<img src="link ảnh" titler="Chú thích ảnh" width="kích thước ảnh" height="kích thước ảnh" />```
- video: 
```
<video width="500px" height="auto" controls>
<source src="link video" />
</video>
```
- video youtube: 
```<iframe width="500px" height="auto" src="link youtube" frameboder ="0" allowfullscreen> </iframe>```
- nhạc mp3: 
```
<audio controls>
<source src="link nhạc" />
</audio>
```
- Chèn file pdf: ```<object></object>```
- Chèn web: ```<iframe src="Link web" width="Kichsh thước" height="Kích thước" srolling="auto" ></frame>```

# CSS

##CSS là gì?

Nếu HTML được xem như là bộ xương của một website thì CSS chính là da thịt được đắp lên bộ xương đó, mục đích đơn giản là cho website trông đẹp đẽ và chuyên nghiệp hơn.

**CSS** là từ viết tắt của **Cascade Style Sheet**, là ngôn ngữ giúp trình duyệt hiểu được các thiết lập định dạng và bố cục cho trang web. CSS cho phép bạn điều khiển thiết kế của nhiều thành phần HTML chỉ với duy nhất 1 vùng chọn CSS. Điều này giúp giảm thiểu thời gian thiết kế và chỉnh sửa, khi bạn có thể tách biệt được cấu trúc (HTML) và định dạng (CSS).

CSS cho phép bạn đưa các thông tin định nghĩa thẻ thông qua nhiều con đường khác nhau. Style có thể được quy định ở trong chỉ một thẻ HTML, được quy định trong 1 trang web hoặc ở trong một file CSS bên ngoài.

**1. Cú pháp cơ bản của CSS**
```
VÙNG-CHỌN {
  Thuộc-tính-1: giá-trị-1;
  Thuộc-tính-2: giá-trị-2;
}
```
Cú pháp cơ bản ủa Css gồm 3 phần:
- **Vùng chọn (selector):**
Là lựa chọn các thẻ HTML trên cấu trúc phân cấp của HTML. Vùng được chọn có thể được tạo ra dựa trên nhiều yếu tố như định danh (id), tên lớp (class), quan hệ cha-con-hậu duệ... có thể xem một số ví dụ trực quan về chọn vùng CSS tại [W3s](https://www.w3schools.com/cssref/css_selectors.asp)
- **Thuộc tính (property):** Là yếu tố bạn muốn thay đổi ở các thẻ HTML thuộc vùng chọn. Danh sách thuộc tính có thể xem thêm tại [W3s](https://www.w3schools.com/cssref/default.asp)
- **Giá trị (value):** Mỗi thuộc tính sẽ yêu cầu một giá trị khác nhau. Đó có thể là 1 từ khóa định sẵn ```(none, block)```, một tên màu hay mã màu, ```(black,white,#000,#fffff)```, hay một giá trị kích thước tính bằng ```px,em,rem,%,...```

**2. Các vùng chọn CSS(selector) cần cho biết blogger**

- **#ID**
Dấu # được sử dụng để chọn một thẻ HTML có định danh cụ thể (ID). Do đó, bản chất của việc sử dụng ID không thể tái sử dụng. Hãy chắc chắn rằng việc gán ID cho thẻ HTML và chọn thẻ này bằng ID này là cách duy nhất bạn có thể định dạng cho nó.
```<div id="vi-du">```
- **.Class**
Dấu “.” đại diện cho tên lớp. Nhiều thẻ HTML có thể có cùng tên lớp. Do đó, sự khác nhau giữa ID và Class là: ID chỉ cho phép chọn 1 phần tử, còn Class cho phép bạn chọn nhiều thẻ HTML cùng lúc.
```<p class="grand-child">Yêu màu tím. Sống nội tâm. Hay khóc thầm. Nhưng không gay.</p>```
- **A.Class**
Vùng này giúp xác định tất cả các thẻ HTML cùng thuộc một lớp
```<p class="grand-child">Yêu màu tím. Sống nội tâm. Hay khóc thầm. Nhưng không gay.</p>```
- **A B**
Vùng này còn được gọi là vùng chọn hậu duệ (descendant). Vùng chọn này sẽ xác định tất cả các thẻ B nằm bên trong thẻ A không kể phân cấp, ngôi thứ như là con, là cháu, là chắt chút chít...
```
<div id="vi-du">
  <h2>Ali</h2>
  *<p>Hello Wold.</p>*
  <div>
    *<p class="grand-child">Yêu màu tím. Sống nội tâm. Hay khóc thầm. Nhưng không gay.</p>*
  </div>
</div>
```
- **A > B**
Vùng này còn được gọi là vùng chọn con (child), và có nét tương đồng với vùng chọn hậu duệ. Tuy nhiên vùng chọn này chỉ xác định tất cả các thẻ B là con trực tiếp của thẻ A, chứ không nằm bên trong thẻ khác.
```<div id="vi-du">
  <h2>Ali</h2>
  *<p>Hello Wold.</p>*
  <div>
    <p class="grand-child">Yêu màu tím. Sống nội tâm. Hay khóc thầm. Nhưng không gay.</p>
  </div>
</div>
```
Xem ví dụ trực quan với giải thích cụ thể hơn [tại đây]()

**3. Pro tips**
- [CodemyUI](https://codemyui.com/) – Thư viện các snippet dành cho CSS.
- [CSS Properties](http://www.htmldog.com/reference/cssproperties/) - Giải thích các loại giá trị trong các thuộc tính CSS.
- [CSS3 Clickchart](http://css3clickchart.com/#border-radius) Giải thích ý nghĩa các thuộc tính trong CSS3, có ví dụ cụ thể.
- [Color Hex](http://www.color-hex.com/) - Thư viện màu
- [CSS3 Selector Explained](http://www.456bereastreet.com/archive/200601/css_3_selectors_explained/) -  Giải nghĩa cách sử dụng các quy tắc vùng chọn trong CSS3.
- [Ultimate CSS3](http://www.colorzilla.com/gradient-editor/) - Gradient – Công cụ tạo background dạng gradient bằng CSS3 rất đáng sử dụng.
- [CSS3 Marker](http://www.css3maker.com/) - Tự tạo mã CSS3 nhanh chóng.
- [Top 11 best CSS editor](http://www.hongkiat.com/blog/top-css-editors-reviewed/) - Danh sách các công cụ hỗ trợ viết CSS tốt nhất.