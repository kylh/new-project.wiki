# HTML


## HTML là gì?

HTML là viết tắt của chữ HyperText Markup Language.

HTML được ví như là bộ xương của một giao diện website, dù nó là dành cho WordPress hay bất cứ website nào. “Bộ xương” này sẽ giúp chúng ta xác định bố cục trên mỗi website và đánh dấu lại các phần đó bằng các thẻ (tag) nhất định, sau đó nó sẽ tự xác định mỗi đối tượng được đánh dấu mang một vài trò riêng trong website.

Hypertext (siêu văn bản): là một đoạn text bất kì nhưng có chứa link đến một nguồn thông tin khác (như một đoạn văn bản khác, một địa chỉ website, hình ảnh, âm thanh…)

Ngôn ngữ đánh dấu này sẽ là cầu nối của sự giao tiếp giữa người dùng và trình duyệt, giúp trình duyệt hiểu được cách thức hiển thị trang web. 

Thẻ HTML được định nghĩa bằng một cặp từ khóa nằm giữa dấu < và dấu >, và báo cho trình duyệt biết cách thức hiển thị đoạn kí tự bên trong thẻ HTML đó.

**VD: **

- **Thẻ in đậm:**
    ```<b>A</b>```
- *Thẻ in nghiêng:*
    ```<i>A</i>```
- <u>Thẻ gạch chân:</u>
    ```<u>A</u>```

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
- Cẩn thận gặp lỗi khi đóng thẻ, mở thẻ trong trường hợp có nhiều thẻ lồng nhau: ```<p><h1>Tiêu đề</p></h1>```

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
<b> - Bold text
<strong> - Important text
<i> - Italic text
<em> - Emphasized text
<mark> - Marked text
<small> - Smaller text
<del> - Deleted text
<ins> - Inserted text
<sub> - Subscript text
<sup> - Superscript text
```
- **Phân đoạn:**
```<!-- Comment: thẻ p dùng để đánh dấu đoạn văn,
tách riêng với những đoạn text bình thường-->
<p>Đoạn văn bản</p> 
 
<!-- Comment: br là thẻ đơn, nên bạn không cần thẻ đóng -->
Xuống dòng với <br>
 
<!-- Comment: trích dẫn từ nguồn khác -->
<blockquote>"abc" ~ Ali</blockquote>
```

- **Danh sách:** 
có 2 loại là danh sách có đánh số thứ tự ```<ol>``` và danh sách không đánh số thứ tự ```<ul>```. Bên trong các thẻ danh sách này, các phần tử được đánh dấu với thẻ ```<li>```.

```
<!-- Comment: Danh sách có sắp xếp thứ tự -->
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

- **Màu sắc:**

1. Text color: 
```
<h1 style="color:Tomato;">Hello World</h1>
<p style="color:DodgerBlue;">Lorem ipsum...</p>
<p style="color:MediumSeaGreen;">Ut wisi enim...</p>
```
2. Border color:
```
<h1 style="border:2px solid Tomato;">Hello World</h1>
<h1 style="border:2px solid DodgerBlue;">Hello World</h1>
<h1 style="border:2px solid Violet;">Hello World</h1>
```
3. Color value:
```
<h1 style="background-color:rgb(255, 99, 71);">...</h1>
<h1 style="background-color:#ff6347;">...</h1>
```
4. CSS:
```
Use the HTML style attribute for inline styling
Use the HTML <style> element to define internal CSS
Use the HTML <link> element to refer to an external CSS file
Use the HTML <head> element to store <style> and <link> elements
Use the CSS color property for text colors
Use the CSS font-family property for text fonts
Use the CSS font-size property for text sizes
Use the CSS border property for borders
Use the CSS padding property for space inside the border
Use the CSS margin property for space outside the border
```
5. Links:
- links:
```
Use the <a> element to define a link
Use the href attribute to define the link address
Use the target attribute to define where to open the linked document
Use the <img> element (inside <a>) to use an image as a link
Use the mailto: scheme inside the href attribute to create a link that opens the user's email program
```

- Color link:

Tại đây, một liên kết không được truy cập sẽ có màu xanh lục không có gạch dưới. Một liên kết đã truy cập sẽ có màu hồng không có gạch dưới. Một liên kết đang hoạt động sẽ có màu vàng và được gạch chân. Ngoài ra, khi di chuột qua một liên kết (a: hover), nó sẽ chuyển sang màu đỏ và được gạch chân:
```
<style>
a:link {
  color: green;
  background-color: transparent;
  text-decoration: none;
}

a:visited {
  color: pink;
  background-color: transparent;
  text-decoration: none;
}

a:hover {
  color: red;
  background-color: transparent;
  text-decoration: underline;
}

a:active {
  color: yellow;
  background-color: transparent;
  text-decoration: underline;
}
</style>
```
- Bookmarks:
```
Use the id attribute (id="value") to define bookmarks in a page
Use the href attribute (href="#value") to link to the bookmark
```
Ví dụ: 
```<a href="#C4">Jump to Chapter 4</a>```
You can also add a link to a bookmark on another page:
```<a href="html_demo.html#C4">Jump to Chapter 4</a>```
6. Images
- Images: ```<img src="url" alt="alternatetext">```
- Images maps: Khác với các thẻ <img> khác thì thẻ img map phải thêm thuộc tính ```usermap:```
```
<img src="workplace.jpg" alt="Workplace" usemap="#workmap">
<map name="workmap">
  <area shape="rect" coords="34,44,270,350" alt="Computer" href="computer.htm">
</map>
```
Thuộc tính shape:
```
rect - defines a rectangular region
circle - defines a circular region
poly - defines a polygonal region
default - defines the entire region
```


Bổ xung các thẻ có thể tìm hiểu thêm tại: [https://developer.mozilla.org/en-US/docs/Web/HTML/element](https://developer.mozilla.org/en-US/docs/Web/HTML/element)

Hoặc xem tại: [https://www.w3schools.com/html/default.asp](https://www.w3schools.com/html/default.asp)

- **body:** Chứa toàn bộ nội dung văn bản của web
- **hình ảnh:** ```<img src="link ảnh" titler="Chú thích ảnh" width="kích thước ảnh" height="kích thước ảnh" />```
- **video:** 
```
<video width="500px" height="auto" controls>
<source src="link video" />
</video>
```
- **video youtube:** 
```<iframe width="500px" height="auto" src="link youtube" frameboder ="0" allowfullscreen> </iframe>```
- **nhạc mp3:**
```
<audio controls>
<source src="link nhạc" />
</audio>
```
- **Chèn file pdf:** ```<object></object>```
- **Chèn web:** ```<iframe src="Link web" width="Kichsh thước" height="Kích thước" srolling="auto" ></frame>```

# CSS

## CSS là gì?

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



**3. Pro tips**
- [CodemyUI](https://codemyui.com/) – Thư viện các snippet dành cho CSS.
- [CSS Properties](http://www.htmldog.com/reference/cssproperties/) - Giải thích các loại giá trị trong các thuộc tính CSS.
- [CSS3 Clickchart](http://css3clickchart.com/#border-radius) Giải thích ý nghĩa các thuộc tính trong CSS3, có ví dụ cụ thể.
- [Color Hex](http://www.color-hex.com/) - Thư viện màu
- [CSS3 Selector Explained](http://www.456bereastreet.com/archive/200601/css_3_selectors_explained/) -  Giải nghĩa cách sử dụng các quy tắc vùng chọn trong CSS3.
- [Ultimate CSS3](http://www.colorzilla.com/gradient-editor/) - Gradient – Công cụ tạo background dạng gradient bằng CSS3 rất đáng sử dụng.
- [CSS3 Marker](http://www.css3maker.com/) - Tự tạo mã CSS3 nhanh chóng.
