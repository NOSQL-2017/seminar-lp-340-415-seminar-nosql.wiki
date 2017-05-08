# RethinkDB
## RethinkDB là gì?
* là 1 cơ sở dữ liệu mã nguồn mở thích hợp để xây dựng ứng dụng thời gian thực
* dữ liệu được lưu dưới dạng Json document và không có schema tương tự như mongodb
* cơ sở dữ liệu dễ dàng scale
## Vì sao phù hợp để xây dựng ứng dụng thời gian thực
* RethinkDB cho thông báo những thay đổi của cơ sở dữ liệu
* Cơ sở dữ liệu đẩy những thay đổi này thẳng dến ứng dụng giúp làm giàm giảm thời gian thiết kế ứng dụng
## Cấu trúc của RethinkDB
* Database -> table -> Document


## Điểm khác biệt giữa RethinkDB và MongoDb
* RethinkDB hỗ trợ truy vấn lồng và kết bảng
* MongoDB không hỗ trợ thông báo thay đổi của cơ sở dữ liệu
## ReQl
* ReQl là ngôn ngữ truy vấn của RethinkDb 
* ReQl rất tiện dụng để xử lý những document dạng Json 
* ReQl được nhúng trong ngôn ngữ lập trình bằng cách gọi hàm, thay vì phải viết câu truy vấn chuỗi string hay tạo các object Json để truy vấn
* Câu truy vấn của ReQl có thể nối với nhau bằng dấu "."
````
r.table('users').pluck('first_name').distinct().count()
//đếm tất cả  loại first_name khác nhau của bảng user
````
* tất cả những truy vấn của ReQl thực hiện trên server

## Changefeeds
* Changefeeds cập nhật những thông báo thay đổi của câu truy vấn cơ sở dữ liệu
````
r.table("users").changes()
````

