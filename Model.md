# Model
Eventual goal:

- Một ứng dụng để quả lý đồ vật trong nhà.
Có thể nhập thông tin, hình ảnh, mã sản phẩm, số tiền, số tiền đã trả cho món đồ đó, nhập bảo hành, hạn sử dụng,...

- Khi sử dụng ứng dụng này, người sử dụng có thể nhanh chóng tra cứu được thông tin của các món đồ đang có.

- Ứng dụng có tính năng thông báo đồ vật, sản phẩm sắp hết hạn sử dụng, lần cuối cùng sử dụng là bao giờ, hoặc là đã mua cách đây 6 tháng mà không mang ra sử dụng.

Entity - the description of some thing in your database.

Record - is the single instance of an entity

Every Record will have:
- Create At - datetime
- Updated At - datetime
- Deleted At - datetime
- Delete soft

## Entities in an Home Inventory System

* [] User
* [] Item
* [] Item Type
* [] Comment
* [] Manufacturer
* [] Warranty
* [] Item Location
* [] Item Purchase Location

Step 1 :
- User: 
+ id - serial
+ email - text
+ name - text
+ password - text
+ last_login - datetime

- item:
+ id - serial
+ user_id - int
+ name - text
+ purchase_date - datetime
+ purchase_location - text
+ quantity - number
+ item_type - text
+ description - text
+ price - number
+ where_buy - text
+ expiration_date - datetime
+ last_used - datetime
+ weight - number
+ length - number
+ width - number
+ height - number
+ image_url - text
+ related_item - text

Question:
-  Về mặt cơ bản, có thể viết được bảng item như trên, để sử dụng vào ứng đụng được không, giải thích lý do.

Step 2:
-  Tách bảng và giải thích lý do tạo từng bảng.