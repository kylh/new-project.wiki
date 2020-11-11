# Jquery user interface

## Interactions

### Draggable

Cho phép di chuyển các phần tử bằng chuột.

1. Default functionality

```
<script>
  $(function() {
    $("#draggable").draggable();
  });
</script>

<body> 
<div id="draggable" class="ui-widget-content">
  <p>Drag me around</p>
</div>
</body>
```
[link demo](https://jqueryui.com/draggable/)

2. Auto-scroll

Khi kéo phần tử tới cuối trang, tự động scroll xuống tiếp đến khi dừng chuột(Có thể kéo mở rộng xuống dưới hoặc sang phải)
```
$( function() {
    $( "#draggable" ).draggable({ scroll: true });
    $( "#draggable2" ).draggable({ scroll: true, scrollSensitivity: 100 });
    $( "#draggable3" ).draggable({ scroll: true, scrollSpeed: 100 });
  } );
<body>
<div id="draggable" class="ui-widget-content">
  <p>Scroll set to true, default settings</p>
</div>
 
<div id="draggable2" class="ui-widget-content">
  <p>scrollSensitivity set to 100</p>
</div>
 
<div id="draggable3" class="ui-widget-content">
  <p>scrollSpeed set to 100</p>
</div>
 
<div style="height: 5000px; width: 1px;"></div>
</body>
```
[Link demo](https://jqueryui.com/draggable/#scroll)

3. Constrain Movement

Thiết lập kéo theo hướng được chỉ định hoặc khoanh vùng phạm vi hoạt động của phần tử.

```
$( function() {
    $( "#draggable" ).draggable({ axis: "y" });
    $( "#draggable2" ).draggable({ axis: "x" });
 
    $( "#draggable3" ).draggable({ containment: "#containment-wrapper", scroll: false });
    $( "#draggable4" ).draggable({ containment: "parent" });
  } );

<body>
<h3>Constrain movement along an axis:</h3>
 
<div id="draggable" class="draggable ui-widget-content">
  <p>I can be dragged only vertically</p>
</div>
 
<div id="draggable2" class="draggable ui-widget-content">
  <p>I can be dragged only horizontally</p>
</div>
 
<h3>Or to within another DOM element:</h3>
<div id="containment-wrapper">
  <div id="draggable3" class="draggable ui-widget-content">
    <p>I'm contained within the box</p>
  </div>
 
  <div class="draggable ui-widget-content">
    <p id="draggable4" class="ui-widget-header">I'm contained within my parent</p>
  </div>
</div>
</body>
```
[Link demo](https://jqueryui.com/draggable/#constrain-movement)

4. Cursor style

Vị trí con trỏ đối với phần tử khi kéo thả.

```
$( function() {
    $( "#draggable" ).draggable({ cursor: "move", cursorAt: { top: 56, left: 56 } });
    $( "#draggable2" ).draggable({ cursor: "crosshair", cursorAt: { top: -5, left: -5 } });
    $( "#draggable3" ).draggable({ cursorAt: { bottom: 0 } });
  } );
<body>
 
<div id="draggable" class="ui-widget-content">
  <p>I will always stick to the center (relative to the mouse)</p>
</div>
 
<div id="draggable2" class="ui-widget-content">
  <p>My cursor is at left -5 and top -5</p>
</div>
 
<div id="draggable3" class="ui-widget-content">
  <p>My cursor position is only controlled for the 'bottom' value</p>
</div>
</body>
```
[Link demo](https://jqueryui.com/draggable/#cursor-style)

5. Events

Ví dụ code sau sẽ hiển thị 3 trạng thái của hoạt động kéo thả là:
- số lần kéo
- khoảng cách đã kéo
- số lần thả chuột ra

```
$( function() {
    var $start_counter = $( "#event-start" ),
      $drag_counter = $( "#event-drag" ),
      $stop_counter = $( "#event-stop" ),
      counts = [ 0, 0, 0 ];
 
    $( "#draggable" ).draggable({
      start: function() {
        counts[ 0 ]++;
        updateCounterStatus( $start_counter, counts[ 0 ] );
      },
      drag: function() {
        counts[ 1 ]++;
        updateCounterStatus( $drag_counter, counts[ 1 ] );
      },
      stop: function() {
        counts[ 2 ]++;
        updateCounterStatus( $stop_counter, counts[ 2 ] );
      }
    });
 
    function updateCounterStatus( $event_counter, new_count ) {
      // first update the status visually...
      if ( !$event_counter.hasClass( "ui-state-hover" ) ) {
        $event_counter.addClass( "ui-state-hover" )
          .siblings().removeClass( "ui-state-hover" );
      }
      // ...then update the numbers
      $( "span.count", $event_counter ).text( new_count );
    }
  } );
<body>
<div id="draggable" class="ui-widget ui-widget-content">
 
  <p>Drag me to trigger the chain of events.</p>
 
  <ul class="ui-helper-reset">
    <li id="event-start" class="ui-state-default ui-corner-all"><span class="ui-icon ui-icon-play"></span>"start" invoked <span class="count">0</span>x</li>
    <li id="event-drag" class="ui-state-default ui-corner-all"><span class="ui-icon ui-icon-arrow-4"></span>"drag" invoked <span class="count">0</span>x</li>
    <li id="event-stop" class="ui-state-default ui-corner-all"><span class="ui-icon ui-icon-stop"></span>"stop" invoked <span class="count">0</span>x</li>
  </ul>
</div>
</body>
```
[Link demo](https://jqueryui.com/draggable/#events)

6. Handles

Xác định điểm cho phép kéo đối tượng.
```
<script>
  $( function() {
    $( "#draggable" ).draggable({ handle: "p" });
    $( "#draggable2" ).draggable({ cancel: "p.ui-widget-header" });
    $( "div, p" ).disableSelection();
  } );
  </script>
<body>
 
<div id="draggable" class="ui-widget-content">
  <p class="ui-widget-header">I can be dragged only by this handle</p>
</div>
 
<div id="draggable2" class="ui-widget-content">
  <p>You can drag me around&hellip;</p>
  <p class="ui-widget-header">&hellip;but you can't drag me by this handle.</p>
</div>
</body>
```
[Link demo](https://jqueryui.com/draggable/#handle)

7. jQuery UI Draggable + Sortable

Kéo thả các đối tượng liền mạch(luôn gọn gàng)
```
<script>
  $( function() {
    $( "#sortable" ).sortable({
      revert: true
    });
    $( "#draggable" ).draggable({
      connectToSortable: "#sortable",
      helper: "clone",
      revert: "invalid"
    });
    $( "ul, li" ).disableSelection();
  } );
  </script>
<body>
<ul>
  <li id="draggable" class="ui-state-highlight">Drag me down</li>
</ul>
 
<ul id="sortable">
  <li class="ui-state-default">Item 1</li>
  <li class="ui-state-default">Item 2</li>
  <li class="ui-state-default">Item 3</li>
  <li class="ui-state-default">Item 4</li>
  <li class="ui-state-default">Item 5</li>
</ul>
</body>
```
[Link demo](https://jqueryui.com/draggable/#sortable)

8. Revert position

Thả chuột ra thì đối tượng về vị trí ban đầu.

```
<script>
  $( function() {
    $( "#draggable" ).draggable({ revert: true });
    $( "#draggable2" ).draggable({ revert: true, helper: "clone" });
  } );
  </script>
<body>
<div id="draggable" class="ui-widget-content">
  <p>Revert the original</p>
</div>
<div id="draggable2" class="ui-widget-content">
  <p>Revert the helper</p>
</div>
</body>
```
[Link demo](https://jqueryui.com/draggable/#revert)

9. Snap to element or grid

Thuộc tính này khiến đối tượng có thể bám vào một phần tử nào đó hoặc cách thức di chuyển của đối tượng.
```
<script>
  $( function() {
    $( "#draggable" ).draggable({ snap: true });
    $( "#draggable2" ).draggable({ snap: ".ui-widget-header" });
    $( "#draggable3" ).draggable({ snap: ".ui-widget-header", snapMode: "outer" });
    $( "#draggable4" ).draggable({ grid: [ 20, 20 ] });
    $( "#draggable5" ).draggable({ grid: [ 80, 80 ] });
  } );
  </script>
  <body>
 
<div id="snaptarget" class="ui-widget-header">
  <p>I'm a snap target</p>
</div>
 
<br style="clear:both">
 
<div id="draggable" class="draggable ui-widget-content">
  <p>Default (snap: true), snaps to all other draggable elements</p>
</div>
 
<div id="draggable2" class="draggable ui-widget-content">
  <p>I only snap to the big box</p>
</div>
 
<div id="draggable3" class="draggable ui-widget-content">
  <p>I only snap to the outer edges of the big box</p>
</div>
 
<div id="draggable4" class="draggable ui-widget-content">
  <p>I snap to a 20 x 20 grid</p>
</div>
 
<div id="draggable5" class="draggable ui-widget-content">
  <p>I snap to a 80 x 80 grid</p>
</div>
</body>
```
[Link demo](https://jqueryui.com/draggable/#snap-to)

10. Visual feedback

Hiển thị demo vị trí đối tượng sau khi kéo.

```
<script>
  $( function() {
    $( "#draggable" ).draggable({ helper: "original" });
    $( "#draggable2" ).draggable({ opacity: 0.7, helper: "clone" });
    $( "#draggable3" ).draggable({
      cursor: "move",
      cursorAt: { top: -12, left: -20 },
      helper: function( event ) {
        return $( "<div class='ui-widget-header'>I'm a custom helper</div>" );
      }
    });
    $( "#set div" ).draggable({ stack: "#set div" });
  } );
  </script>
  <body>
  <h3 class="docs">With helpers:</h3>
 
<div id="draggable" class="ui-widget-content">
  <p>Original</p>
</div>
 
<div id="draggable2" class="ui-widget-content">
  <p>Semi-transparent clone</p>
</div>
 
<div id="draggable3" class="ui-widget-content">
  <p>Custom helper (in combination with cursorAt)</p>
</div>
 
<h3 class="docs">Stacked:</h3>
<div id="set">
  <div class="ui-widget-content">
    <p>We are draggables..</p>
  </div>
 
  <div class="ui-widget-content">
    <p>..whose z-indexes are controlled automatically..</p>
  </div>
 
  <div class="ui-widget-content">
    <p>..with the stack option.</p>
  </div>
</div>
</body>
```
[Link demo](https://jqueryui.com/draggable/#visual-feedback)

### Droppable

Tạo mục tiêu cho các phần tử có thể kéo đến.

1. Default functionality

Tạo 1 phần tử cho phép kéo bất kỳ phần tử DOM nào đến.

```
<script>
  $( function() {
    $( "#draggable" ).draggable();
    $( "#droppable" ).droppable({
      drop: function( event, ui ) {
        $( this )
          .addClass( "ui-state-highlight" )
          .find( "p" )
            .html( "Dropped!" );
      }
    });
  } );
  </script>
<body>
<div id="draggable" class="ui-widget-content">
  <p>Drag me to my target</p>
</div>
<div id="droppable" class="ui-widget-header">
  <p>Drop here</p>
</div>
</body>
```
[Link demo](https://jqueryui.com/droppable/)

2. Accept

Tạo 1 phần tử DOM được chỉ định để kéo.

```
<script>
  $( function() {
    $( "#draggable, #draggable-nonvalid" ).draggable();
    $( "#droppable" ).droppable({
      accept: "#draggable",
      classes: {
        "ui-droppable-active": "ui-state-active",
        "ui-droppable-hover": "ui-state-hover"
      },
      drop: function( event, ui ) {
        $( this )
          .addClass( "ui-state-highlight" )
          .find( "p" )
            .html( "Dropped!" );
      }
    });
  } );
</script>
<body>
<div id="draggable-nonvalid" class="ui-widget-content">
  <p>I'm draggable but can't be dropped</p>
</div>
<div id="draggable" class="ui-widget-content">
  <p>Drag me to my target</p>
</div>
 
<div id="droppable" class="ui-widget-header">
  <p>accept: '#draggable'</p>
</div>
</body>
```
[Link demo](https://jqueryui.com/droppable/#accepted-elements)

3. Prevent propagation

Khi làm việc với các tập tin thả xuống lồng nhau - ví dụ: bạn có thể có cấu trúc thư mục có thể chỉnh sửa được hiển thị dưới dạng cây, với các nút thư mục và tài liệu - tùy chọn greedy được đặt thành true ngăn sự lan truyền sự kiện khi có thể kéo thả trên một nút con (có thể kéo xuống).

Mô tả: có 2 trường hợp:
- 1: Cho vào cha thì trường cha xác nhận, Cho vào con thì trường con xác nhận.
- 2: Cho vào cha thì trường cha xác nhận, Cho vào con thì cả con và cha xác nhận.
- 3: (tự viết thêm các trường hợp còn lại... chưa có code)
```
<script>
  $( function() {
    $( "#draggable" ).draggable();
 
    $( "#droppable, #droppable-inner" ).droppable({
      classes: {
        "ui-droppable-active": "ui-state-active",
        "ui-droppable-hover": "ui-state-hover"
      },
      drop: function( event, ui ) {
        $( this )
          .addClass( "ui-state-highlight" )
          .find( "> p" )
            .html( "Dropped!" );
        return false;
      }
    });
 
    $( "#droppable2, #droppable2-inner" ).droppable({
      greedy: true,
      classes: {
        "ui-droppable-active": "ui-state-active",
        "ui-droppable-hover": "ui-state-hover"
      },
      drop: function( event, ui ) {
        $( this )
          .addClass( "ui-state-highlight" )
          .find( "> p" )
            .html( "Dropped!" );
      }
    });
  } );
</script>
<body>
<div id="draggable" class="ui-widget-content">
  <p>Drag me to my target</p>
</div>
 
<div id="droppable" class="ui-widget-header">
  <p>Outer droppable</p>
  <div id="droppable-inner" class="ui-widget-header">
    <p>Inner droppable (not greedy)</p>
  </div>
</div>
 
<div id="droppable2" class="ui-widget-header">
  <p>Outer droppable</p>
  <div id="droppable2-inner" class="ui-widget-header">
    <p>Inner droppable (greedy)</p>
  </div>
</div>
</body>
```
[Link demo](https://jqueryui.com/droppable/#propagation)

4. Revert dranggable position

Trả lại vị trí ban đầu và giữ nguyên nếu kéo đến đúng vị trí chỉ định cho phép.
```
<script>
  $( function() {
    $( "#draggable" ).draggable({ revert: "valid" });
    $( "#draggable2" ).draggable({ revert: "invalid" });
 
    $( "#droppable" ).droppable({
      classes: {
        "ui-droppable-active": "ui-state-active",
        "ui-droppable-hover": "ui-state-hover"
      },
      drop: function( event, ui ) {
        $( this )
          .addClass( "ui-state-highlight" )
          .find( "p" )
            .html( "Dropped!" );
      }
    });
  } );
</script>
<body>
<div id="draggable" class="ui-widget-content">
  <p>I revert when I'm dropped</p>
</div>
 
<div id="draggable2" class="ui-widget-content">
  <p>I revert when I'm not dropped</p>
</div>
 
<div id="droppable" class="ui-widget-header">
  <p>Drop me here</p>
</div>
</body>
```
[Link demo](https://jqueryui.com/droppable/#revert)

5. Simple photo manager

Bạn có thể xóa hình ảnh bằng cách kéo nó vào Trash hoặc chọn ấn thùng rác ở ảnh.

Bạn có thể revert lại hình ảnh bằng cách kéo nó ra khỏi Trash hoặc chọn revert ở từng ảnh

Bạn có thể phóng to hình ảnh nếu chọn chức năng phóng to.

```
<script>
  $( function() {
 
    // There's the gallery and the trash
    var $gallery = $( "#gallery" ),
      $trash = $( "#trash" );
 
    // Let the gallery items be draggable
    $( "li", $gallery ).draggable({
      cancel: "a.ui-icon", // clicking an icon won't initiate dragging
      revert: "invalid", // when not dropped, the item will revert back to its initial position
      containment: "document",
      helper: "clone",
      cursor: "move"
    });
 
    // Let the trash be droppable, accepting the gallery items
    $trash.droppable({
      accept: "#gallery > li",
      classes: {
        "ui-droppable-active": "ui-state-highlight"
      },
      drop: function( event, ui ) {
        deleteImage( ui.draggable );
      }
    });
 
    // Let the gallery be droppable as well, accepting items from the trash
    $gallery.droppable({
      accept: "#trash li",
      classes: {
        "ui-droppable-active": "custom-state-active"
      },
      drop: function( event, ui ) {
        recycleImage( ui.draggable );
      }
    });
 
    // Image deletion function
    var recycle_icon = "<a href='link/to/recycle/script/when/we/have/js/off' title='Recycle this image' class='ui-icon ui-icon-refresh'>Recycle image</a>";
    function deleteImage( $item ) {
      $item.fadeOut(function() {
        var $list = $( "ul", $trash ).length ?
          $( "ul", $trash ) :
          $( "<ul class='gallery ui-helper-reset'/>" ).appendTo( $trash );
 
        $item.find( "a.ui-icon-trash" ).remove();
        $item.append( recycle_icon ).appendTo( $list ).fadeIn(function() {
          $item
            .animate({ width: "48px" })
            .find( "img" )
              .animate({ height: "36px" });
        });
      });
    }
 
    // Image recycle function
    var trash_icon = "<a href='link/to/trash/script/when/we/have/js/off' title='Delete this image' class='ui-icon ui-icon-trash'>Delete image</a>";
    function recycleImage( $item ) {
      $item.fadeOut(function() {
        $item
          .find( "a.ui-icon-refresh" )
            .remove()
          .end()
          .css( "width", "96px")
          .append( trash_icon )
          .find( "img" )
            .css( "height", "72px" )
          .end()
          .appendTo( $gallery )
          .fadeIn();
      });
    }
 
    // Image preview function, demonstrating the ui.dialog used as a modal window
    function viewLargerImage( $link ) {
      var src = $link.attr( "href" ),
        title = $link.siblings( "img" ).attr( "alt" ),
        $modal = $( "img[src$='" + src + "']" );
 
      if ( $modal.length ) {
        $modal.dialog( "open" );
      } else {
        var img = $( "<img alt='" + title + "' width='384' height='288' style='display: none; padding: 8px;' />" )
          .attr( "src", src ).appendTo( "body" );
        setTimeout(function() {
          img.dialog({
            title: title,
            width: 400,
            modal: true
          });
        }, 1 );
      }
    }
 
    // Resolve the icons behavior with event delegation
    $( "ul.gallery > li" ).on( "click", function( event ) {
      var $item = $( this ),
        $target = $( event.target );
 
      if ( $target.is( "a.ui-icon-trash" ) ) {
        deleteImage( $item );
      } else if ( $target.is( "a.ui-icon-zoomin" ) ) {
        viewLargerImage( $target );
      } else if ( $target.is( "a.ui-icon-refresh" ) ) {
        recycleImage( $item );
      }
 
      return false;
    });
  } );
</script>
<body>
<div class="ui-widget ui-helper-clearfix">
<ul id="gallery" class="gallery ui-helper-reset ui-helper-clearfix">
  <li class="ui-widget-content ui-corner-tr">
    <h5 class="ui-widget-header">High Tatras</h5>
    <img src="images/high_tatras_min.jpg" alt="The peaks of High Tatras" width="96" height="72">
    <a href="images/high_tatras.jpg" title="View larger image" class="ui-icon ui-icon-zoomin">View larger</a>
    <a href="link/to/trash/script/when/we/have/js/off" title="Delete this image" class="ui-icon ui-icon-trash">Delete image</a>
  </li>
  <li class="ui-widget-content ui-corner-tr">
    <h5 class="ui-widget-header">High Tatras 2</h5>
    <img src="images/high_tatras2_min.jpg" alt="The chalet at the Green mountain lake" width="96" height="72">
    <a href="images/high_tatras2.jpg" title="View larger image" class="ui-icon ui-icon-zoomin">View larger</a>
    <a href="link/to/trash/script/when/we/have/js/off" title="Delete this image" class="ui-icon ui-icon-trash">Delete image</a>
  </li>
  <li class="ui-widget-content ui-corner-tr">
    <h5 class="ui-widget-header">High Tatras 3</h5>
    <img src="images/high_tatras3_min.jpg" alt="Planning the ascent" width="96" height="72">
    <a href="images/high_tatras3.jpg" title="View larger image" class="ui-icon ui-icon-zoomin">View larger</a>
    <a href="link/to/trash/script/when/we/have/js/off" title="Delete this image" class="ui-icon ui-icon-trash">Delete image</a>
  </li>
  <li class="ui-widget-content ui-corner-tr">
    <h5 class="ui-widget-header">High Tatras 4</h5>
    <img src="images/high_tatras4_min.jpg" alt="On top of Kozi kopka" width="96" height="72">
    <a href="images/high_tatras4.jpg" title="View larger image" class="ui-icon ui-icon-zoomin">View larger</a>
    <a href="link/to/trash/script/when/we/have/js/off" title="Delete this image" class="ui-icon ui-icon-trash">Delete image</a>
  </li>
</ul>
<div id="trash" class="ui-widget-content ui-state-default">
  <h4 class="ui-widget-header"><span class="ui-icon ui-icon-trash">Trash</span> Trash</h4>
</div>
</div>
</body>
```
[Link demo](https://jqueryui.com/droppable/#photo-manager)

6. Visual feedback

Hiển thị demo khi kéo DOM qua các vị trí chỉ chịnh.

```
</style>
  <script src="https://code.jquery.com/jquery-1.12.4.js"></script>
  <script src="https://code.jquery.com/ui/1.12.1/jquery-ui.js"></script>
  <script>
  $( function() {
    $( "#draggable" ).draggable();
    $( "#droppable" ).droppable({
      classes: {
        "ui-droppable-hover": "ui-state-hover"
      },
      drop: function( event, ui ) {
        $( this )
          .addClass( "ui-state-highlight" )
          .find( "p" )
            .html( "Dropped!" );
      }
    });
 
    $( "#draggable2" ).draggable();
    $( "#droppable2" ).droppable({
      accept: "#draggable2",
      classes: {
        "ui-droppable-active": "ui-state-default"
      },
      drop: function( event, ui ) {
        $( this )
          .addClass( "ui-state-highlight" )
          .find( "p" )
            .html( "Dropped!" );
      }
    });
  } );
  </script>
<body>
<h3>Feedback on hover:</h3>
 
<div id="draggable" class="ui-widget-content">
  <p>Drag me to my target</p>
</div>
 
<div id="droppable" class="ui-widget-header">
  <p>Drop here</p>
</div>
 
<h3>Feedback on activating draggable:</h3>
 
<div id="draggable2" class="ui-widget-content">
  <p>Drag me to my target</p>
</div>
 
<div id="droppable2" class="ui-widget-header">
  <p>Drop here</p>
</div>
</body>
```
[Link demo](https://jqueryui.com/droppable/#visual-feedback)

### Risizable
1. Default functionality

Cho phép thay đổi size của đối tượng.
```
<script>
  $( function() {
    $( "#resizable" ).resizable();
  } );
</script>
<body>
<div id="resizable" class="ui-widget-content">
  <h3 class="ui-widget-header">Resizable</h3>
</div>
</body>
```
2. Animate (hoạt ảnh)

Thêm hoạt ảnh tăng size đối tượng sau khi kéo.
```
<script>
  $( function() {
    $( "#resizable" ).resizable({
      animate: true
    });
  } );
</script>
</head>
<body>
<div id="resizable" class="ui-widget-content">
  <h3 class="ui-widget-header">Animate</h3>
</div>
</body>
```
3. Constrain resize area

Xác định khu vực hoạt động của đối tượng. (khoanh vùng cho phép)

```
<script>
  $( function() {
    $( "#resizable" ).resizable({
      containment: "#container"
    });
  } );
</script>
<body>
<div id="container" class="ui-widget-content">
  <h3 class="ui-widget-header">Containment</h3>
  <div id="resizable" class="ui-state-active">
    <h3 class="ui-widget-header">Resizable</h3>
  </div>
</div>
</body>
```
4. helper

Chỉ hiển thị đường viền của phần tử trong khi thay đổi kích thước bằng cách setting helper thành 1 lớp CSS.

```
<script>
  $( function() {
    $( "#resizable" ).resizable({
      helper: "ui-resizable-helper"
    });
  } );
</script>
<body>
<div id="resizable" class="ui-widget-content">
  <h3 class="ui-widget-header">Helper</h3>
</div>
</body>
```
[Link demo](https://jqueryui.com/resizable/#helper)

5. Maximum/minimum size

Setting size max và side min có thể thay đổi
```
<script>
  $( function() {
    $( "#resizable" ).resizable({
      maxHeight: 250,
      maxWidth: 350,
      minHeight: 150,
      minWidth: 200
    });
  } );
</script>
<body>
<div id="resizable" class="ui-widget-content">
  <h3 class="ui-widget-header">Resize larger / smaller</h3>
</div>
</body>
```
6. Preserve aspect ratio

Setting tỉ lệ dài và rộng. Thay đổi 1 cạnh thì cạnh còn lại cũng tăng để tỉ lệ giữa 2 cạnh là 1 hằng số không đổi (const)

```
<script>
  $( function() {
    $( "#resizable" ).resizable({
      aspectRatio: 16 / 9
    });
  } );
</script>
<body>
<div id="resizable" class="ui-widget-content">
  <h3 class="ui-widget-header">Preserve aspect ratio</h3>
</div>
</body>
```

[Link demo](https://jqueryui.com/resizable/#aspect-ratio)

7. Snap to grid

Gắn phần tử có thể thay đổi kích thước vào lưới. Đặt kích thước của ô lưới (chiều cao và chiều rộng tính bằng pixel) với tùy chọn lưới. Khi kéo qua vị trí phù hợp với lưới thì hoạt ảnh mới thay đổi.

```
<script>
  $( function() {
    $( "#resizable" ).resizable({
      grid: 50
    });
  } );
</script>
<body>
<div id="resizable" class="ui-widget-content">
  <h3 class="ui-widget-header">Grid</h3>
</div>
</body>
```

[Link demo](https://jqueryui.com/resizable/#snap-to-grid)

8. Synchronous resize

Thay đổi kích thước nhiều phần tử đồng thời bằng cách nhấp và kéo các cạnh của một phần tử. 

VD: có 2 phần tử A và B.
Thay đổi kích thước A thì B cũng sẽ tự động thay đổi theo.
Thay đổi kích thước B thì A không thay đổi.

```
<script>
  $( function() {
    $( "#resizable" ).resizable({
      alsoResize: "#also"
    });
    $( "#also" ).resizable();
  } );
</script>
<body>
<div id="resizable" class="ui-widget-header">
  <h3 class="ui-state-active">Resize</h3>
</div>
 
<div id="also" class="ui-widget-content">
  <h3 class="ui-widget-header">will also resize</h3>
</div>
</body>
```

[Link demo](https://jqueryui.com/resizable/#synchronous-resize)

8. Textarea

Có thể thay đổi kích thước có thể được áp dụng cho một vùng văn bản. Điều này cho phép người dùng phóng to vùng chữ lớn hơn để nhập văn xuôi dài hơn.

```
<script>
  $( function() {
    $( "#resizable" ).resizable({
      handles: "se"
    });
  } );
</script>
<body>
<textarea id="resizable" rows="5" cols="20"></textarea>
</body>
```

[Link demo](https://jqueryui.com/resizable/#textarea)

9. Visual feedback

Thay vì hiển thị phần tử thực trong khi thay đổi kích thước, hãy đặt tùy chọn ```ghost``` thành true để hiển thị một phần nửa trong suốt của phần tử.

```
<script>
  $( function() {
    $( "#resizable" ).resizable({
      ghost: true
    });
  } );
</script>
<body>
<div id="resizable" class="ui-widget-content">
  <h3 class="ui-widget-header">Ghost</h3>
</div>
</body>
```

[Link demo](https://jqueryui.com/resizable/#visual-feedback)

### Selectable

1. Default functionality

Cho phép phần tử(hoặc nhóm phần tử) có thể chọn được. Vẽ một hộp bằng con trỏ của bạn để chọn các mục hoặc giữ phím Ctrl để thực hiện nhiều lựa chọn không liền kề.

```
<script>
  $( function() {
    $( "#selectable" ).selectable();
  } );
</script>
<body>
<ol id="selectable">
  <li class="ui-widget-content">Item 1</li>
  <li class="ui-widget-content">Item 2</li>
  <li class="ui-widget-content">Item 3</li>
  <li class="ui-widget-content">Item 4</li>
  <li class="ui-widget-content">Item 5</li>
  <li class="ui-widget-content">Item 6</li>
  <li class="ui-widget-content">Item 7</li>
</ol>
</body>
```

[Link demo](https://jqueryui.com/selectable/)

2. Display as grid

Để sắp xếp các mục có thể chọn dưới dạng lưới, hãy cung cấp cho chúng các kích thước giống hệt nhau và thả nổi chúng bằng CSS.

```
<style>
  #feedback { font-size: 1.4em; }
  #selectable .ui-selecting { background: #FECA40; }
  #selectable .ui-selected { background: #F39814; color: white; }
  #selectable { list-style-type: none; margin: 0; padding: 0; width: 450px; }
  #selectable li { margin: 3px; padding: 1px; float: left; width: 100px; height: 80px; font-size: 4em; text-align: center; }
  </style>
<script>
  $( function() {
    $( "#selectable" ).selectable();
  } );
  </script>
<body>
<ol id="selectable">
  <li class="ui-state-default">1</li>
  <li class="ui-state-default">2</li>
  <li class="ui-state-default">3</li>
  <li class="ui-state-default">4</li>
  <li class="ui-state-default">5</li>
  <li class="ui-state-default">6</li>
  <li class="ui-state-default">7</li>
  <li class="ui-state-default">8</li>
  <li class="ui-state-default">9</li>
  <li class="ui-state-default">10</li>
  <li class="ui-state-default">11</li>
  <li class="ui-state-default">12</li>
</ol>
</body>
```

3. Serialize

Viết một hàm kích hoạt sự kiện dừng để thu thập các giá trị chỉ mục của các mục đã chọn. Trình bày các giá trị dưới dạng phản hồi hoặc chuyển dưới dạng chuỗi dữ liệu

```
<script>
  $( function() {
    $( "#selectable" ).selectable({
      stop: function() {
        var result = $( "#select-result" ).empty();
        $( ".ui-selected", this ).each(function() {
          var index = $( "#selectable li" ).index( this );
          result.append( " #" + ( index + 1 ) );
        });
      }
    });
  } );
  </script>
<body>
<p id="feedback">
<span>You&apos;ve selected:</span> <span id="select-result">none</span>.
</p>
 
<ol id="selectable">
  <li class="ui-widget-content">Item 1</li>
  <li class="ui-widget-content">Item 2</li>
  <li class="ui-widget-content">Item 3</li>
  <li class="ui-widget-content">Item 4</li>
  <li class="ui-widget-content">Item 5</li>
  <li class="ui-widget-content">Item 6</li>
</ol>
</body>
```

### Sortable

1. Default functionality

Cho phép một nhóm các phần tử DOM có thể sắp xếp được. Nhấp vào và kéo một phần tử đến một vị trí mới trong danh sách và các mục khác sẽ điều chỉnh để phù hợp

```
<script>
  $( function() {
    $( "#sortable" ).sortable();
    $( "#sortable" ).disableSelection();
  } );
</script>
<body>
<ul id="sortable">
  <li class="ui-state-default"><span class="ui-icon ui-icon-arrowthick-2-n-s"></span>Item 1</li>
  <li class="ui-state-default"><span class="ui-icon ui-icon-arrowthick-2-n-s"></span>Item 2</li>
  <li class="ui-state-default"><span class="ui-icon ui-icon-arrowthick-2-n-s"></span>Item 3</li>
  <li class="ui-state-default"><span class="ui-icon ui-icon-arrowthick-2-n-s"></span>Item 4</li>
  <li class="ui-state-default"><span class="ui-icon ui-icon-arrowthick-2-n-s"></span>Item 5</li>
  <li class="ui-state-default"><span class="ui-icon ui-icon-arrowthick-2-n-s"></span>Item 6</li>
  <li class="ui-state-default"><span class="ui-icon ui-icon-arrowthick-2-n-s"></span>Item 7</li>
</ul>
</body>
```

[Link demo](https://jqueryui.com/sortable/#connect-lists)

2. Connect lists

Sắp xếp các mục từ danh sách này sang danh sách khác và ngược lại, bằng cách chuyển một bộ chọn vào tùy chọn ```connectWith```. Cách đơn giản nhất để thực hiện việc này là nhóm tất cả các danh sách có liên quan với một lớp CSS, sau đó chuyển lớp đó vào hàm có thể sắp xếp (tức là ```connectWith: '.myclass'```).

```
<style>
  #sortable1, #sortable2 {
    border: 1px solid #eee;
    width: 142px;
    min-height: 20px;
    list-style-type: none;
    margin: 0;
    padding: 5px 0 0 0;
    float: left;
    margin-right: 10px;
  }
  #sortable1 li, #sortable2 li {
    margin: 0 5px 5px 5px;
    padding: 5px;
    font-size: 1.2em;
    width: 120px;
  }
</style>
<script>
  $( function() {
    $( "#sortable1, #sortable2" ).sortable({
      connectWith: ".connectedSortable"
    }).disableSelection();
  } );
</script>
<body>
 
<ul id="sortable1" class="connectedSortable">
  <li class="ui-state-default">Item 1</li>
  <li class="ui-state-default">Item 2</li>
  <li class="ui-state-default">Item 3</li>
  <li class="ui-state-default">Item 4</li>
  <li class="ui-state-default">Item 5</li>
</ul>
 
<ul id="sortable2" class="connectedSortable">
  <li class="ui-state-highlight">Item 1</li>
  <li class="ui-state-highlight">Item 2</li>
  <li class="ui-state-highlight">Item 3</li>
  <li class="ui-state-highlight">Item 4</li>
  <li class="ui-state-highlight">Item 5</li>
</ul>
 
</body>
```

[Link demo](https://jqueryui.com/sortable/#connect-lists)

3. Display as grid

Để sắp xếp các mục có thể sắp xếp dưới dạng lưới, hãy cung cấp cho chúng các kích thước giống hệt nhau và để float bằng cách sử dụng CSS.

```
<style>
  #sortable { list-style-type: none; margin: 0; padding: 0; width: 450px; }
  #sortable li { margin: 3px 3px 3px 0; padding: 1px; float: left; width: 100px; height: 90px; font-size: 4em; text-align: center; }
</style>
<script>
  $( function() {
    $( "#sortable" ).sortable();
    $( "#sortable" ).disableSelection();
  } );
</script>
<body>
<ul id="sortable">
  <li class="ui-state-default">1</li>
  <li class="ui-state-default">2</li>
  <li class="ui-state-default">3</li>
  <li class="ui-state-default">4</li>
  <li class="ui-state-default">5</li>
  <li class="ui-state-default">6</li>
  <li class="ui-state-default">7</li>
  <li class="ui-state-default">8</li>
  <li class="ui-state-default">9</li>
  <li class="ui-state-default">10</li>
  <li class="ui-state-default">11</li>
  <li class="ui-state-default">12</li>
</ul>
</body>
```

[Link demo](https://jqueryui.com/sortable/#display-grid)

4. Drop placeholder

Khi kéo một mục có thể sắp xếp đến một vị trí mới, các mục khác sẽ nhường chỗ cho mục đó bằng cách dịch chuyển để có khoảng trắng giữa chúng. Sử dụng tùy chọn boolean forcePlaceholderSize để đặt kích thước trên trình giữ chỗ.

```
<script>
  $( function() {
    $( "#sortable" ).sortable({
      placeholder: "ui-state-highlight"
    });
    $( "#sortable" ).disableSelection();
  } );
</script>
<body>
<ul id="sortable">
  <li class="ui-state-default">Item 1</li>
  <li class="ui-state-default">Item 2</li>
  <li class="ui-state-default">Item 3</li>
  <li class="ui-state-default">Item 4</li>
  <li class="ui-state-default">Item 5</li>
  <li class="ui-state-default">Item 6</li>
  <li class="ui-state-default">Item 7</li>
</ul>
</body>
```

[Link demo](https://jqueryui.com/sortable/#placeholder)

5. Handle empty lists

Ngăn tất cả các mục trong danh sách bị đưa vào một danh sách trống, riêng biệt bằng cách sử dụng tùy chọn ```dropOnEmpty``` được đặt thành ```false```.

```
<script>
  $( function() {
    $( "ul.droptrue" ).sortable({
      connectWith: "ul"
    });
 
    $( "ul.dropfalse" ).sortable({
      connectWith: "ul",
      dropOnEmpty: false
    });
 
    $( "#sortable1, #sortable2, #sortable3" ).disableSelection();
  } );
</script>
<body>
<ul id="sortable1" class="droptrue">
  <li class="ui-state-default">Can be dropped..</li>
  <li class="ui-state-default">..on an empty list</li>
  <li class="ui-state-default">Item 3</li>
  <li class="ui-state-default">Item 4</li>
  <li class="ui-state-default">Item 5</li>
</ul>
 
<ul id="sortable2" class="dropfalse">
  <li class="ui-state-highlight">Cannot be dropped..</li>
  <li class="ui-state-highlight">..on an empty list</li>
  <li class="ui-state-highlight">Item 3</li>
  <li class="ui-state-highlight">Item 4</li>
  <li class="ui-state-highlight">Item 5</li>
</ul>
</body>
```

[Link demo](https://jqueryui.com/sortable/#empty-lists)

6. Include/ exclude items

Chỉ định mục nào đủ điều kiện để sắp xếp bằng cách chuyển một bộ chọn jQuery vào tùy chọn mục. Các mục bị loại trừ khỏi tùy chọn này không thể sắp xếp, cũng không phải là mục tiêu hợp lệ cho các mục có thể sắp xếp.

```
<script>
  $( function() {
    $( "#sortable1" ).sortable({
      items: "li:not(.ui-state-disabled)"
    });
 
    $( "#sortable2" ).sortable({
      cancel: ".ui-state-disabled"
    });
 
    $( "#sortable1 li, #sortable2 li" ).disableSelection();
  } );
</script>
<body>
<h3 class="docs">Specify which items are sortable:</h3>
 
<ul id="sortable1">
  <li class="ui-state-default">Item 1</li>
  <li class="ui-state-default ui-state-disabled">(I&apos;m not sortable or a drop target)</li>
  <li class="ui-state-default ui-state-disabled">(I&apos;m not sortable or a drop target)</li>
  <li class="ui-state-default">Item 4</li>
</ul>
 
<h3 class="docs">Cancel sorting (but keep as drop targets):</h3>
 
<ul id="sortable2">
  <li class="ui-state-default">Item 1</li>
  <li class="ui-state-default ui-state-disabled">(I&apos;m not sortable)</li>
  <li class="ui-state-default ui-state-disabled">(I&apos;m not sortable)</li>
  <li class="ui-state-default">Item 4</li>
</ul>
</body>
```

[Link demo](https://jqueryui.com/sortable/#items)

7. Portlets

Bật các ```portlet``` (div theo kiểu) dưới dạng có thể sắp xếp và sử dụng tùy chọn ```connectWith``` để cho phép sắp xếp giữa các cột.

```
<style>
  body {
    min-width: 520px;
  }
  .column {
    width: 170px;
    float: left;
    padding-bottom: 100px;
  }
  .portlet {
    margin: 0 1em 1em 0;
    padding: 0.3em;
  }
  .portlet-header {
    padding: 0.2em 0.3em;
    margin-bottom: 0.5em;
    position: relative;
  }
  .portlet-toggle {
    position: absolute;
    top: 50%;
    right: 0;
    margin-top: -8px;
  }
  .portlet-content {
    padding: 0.4em;
  }
  .portlet-placeholder {
    border: 1px dotted black;
    margin: 0 1em 1em 0;
    height: 50px;
  }
  </style>
  <script src="https://code.jquery.com/jquery-1.12.4.js"></script>
  <script src="https://code.jquery.com/ui/1.12.1/jquery-ui.js"></script>
  <script>
  $( function() {
    $( ".column" ).sortable({
      connectWith: ".column",
      handle: ".portlet-header",
      cancel: ".portlet-toggle",
      placeholder: "portlet-placeholder ui-corner-all"
    });
 
    $( ".portlet" )
      .addClass( "ui-widget ui-widget-content ui-helper-clearfix ui-corner-all" )
      .find( ".portlet-header" )
        .addClass( "ui-widget-header ui-corner-all" )
        .prepend( "<span class='ui-icon ui-icon-minusthick portlet-toggle'></span>");
 
    $( ".portlet-toggle" ).on( "click", function() {
      var icon = $( this );
      icon.toggleClass( "ui-icon-minusthick ui-icon-plusthick" );
      icon.closest( ".portlet" ).find( ".portlet-content" ).toggle();
    });
  } );
</script>
<body>
<div class="column">
 
  <div class="portlet">
    <div class="portlet-header">Feeds</div>
    <div class="portlet-content">Lorem ipsum dolor sit amet, consectetuer adipiscing elit</div>
  </div>
 
  <div class="portlet">
    <div class="portlet-header">News</div>
    <div class="portlet-content">Lorem ipsum dolor sit amet, consectetuer adipiscing elit</div>
  </div>
 
</div>
 
<div class="column">
 
  <div class="portlet">
    <div class="portlet-header">Shopping</div>
    <div class="portlet-content">Lorem ipsum dolor sit amet, consectetuer adipiscing elit</div>
  </div>
 
</div>
 
<div class="column">
 
  <div class="portlet">
    <div class="portlet-header">Links</div>
    <div class="portlet-content">Lorem ipsum dolor sit amet, consectetuer adipiscing elit</div>
  </div>
 
  <div class="portlet">
    <div class="portlet-header">Images</div>
    <div class="portlet-content">Lorem ipsum dolor sit amet, consectetuer adipiscing elit</div>
  </div>
 
</div>
</body>
```

[Link demo](https://jqueryui.com/sortable/#portlets)

## Widgets

### Accordion

1. Default functionality

Click tiêu đề để mở rộng nội dung

```
<script>
  $( function() {
    $( "#accordion" ).accordion();
  } );
</script>
<body>
<div id="accordion">
  <h3>Section 1</h3>
  <div>
    <p>
    Đoạn vb1
    </p>
  </div>
  <h3>Section 2</h3>
  <div>
    <p>
    Đoạn vb2
    </p>
  </div>
  <h3>Section 3</h3>
  <div>
    <p>
    Đoạn vb3
    </p>
    <ul>
      <li>List item one</li>
      <li>List item two</li>
      <li>List item three</li>
    </ul>
  </div>
  <h3>Section 4</h3>
  <div>
    <p>
    Đoạn vb4
    </p>
    <p>
    Đoạn vb4
    </p>
  </div>
</div>
</body>
```

[Link demo](https://jqueryui.com/accordion/)

2. Collapase content

Click vào tiêu đề thì mở rộng nội dung. Click lần 2 thì thu lại nội dung đó.

```
<script>
  $( function() {
    $( "#accordion" ).accordion({
      collapsible: true
    });
  } );
</script>
<body>
<div id="accordion">
  <h3>Section 1</h3>
  <div>
    <p>Đoạn vb1</p>
  </div>
  <h3>Section 2</h3>
  <div>
    <p>Đoạn vb2</p>
  </div>
  <h3>Section 3</h3>
  <div>
    <p>Đoạn vb3</p>
    <ul>
      <li>List item one</li>
      <li>List item two</li>
      <li>List item three</li>
    </ul>
  </div>
  <h3>Section 4</h3>
  <div>
    <p>Đoạn vb4</p>
  </div>
</div>
</body>
```

[Link demo](https://jqueryui.com/accordion/#collapsible)