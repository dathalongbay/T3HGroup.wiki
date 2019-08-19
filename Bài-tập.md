### Tạo 1 form html gồm 1 thẻ select với label là địa điểm name là location chứa các tỉnh thành phố của vn ( chỉ cần chọn ra 10 thành phố ) 
### value của thẻ option trong select gắn các số từ 1 cho đến 10
### 1 : bac ninh
### 2 : bac giang
### 3 : quang ninh
### 4 : hai phong
### 5 : nam dinh
### 6 : thanh hoa
### 7 : nghe an
### 8 : lao cai
### 9 : ha nam
### 10 : ha noi
=> hãy viết làm sao để mặc định khi trang được load lên sẽ chọn tp hà nội 
### Tiếp tục trong form đó thêm 1 thẻ input giới tính với name là gener có type = radio với value lần lượt là 0 là nữ 1 là nam => hãy viết làm sao để mặc định khi trang được load lên sẽ chọn giới tính là nam

### Bài 2
### => sau khi làm xong bài bên trên hãy 
### sử dụng 2 biến trong PHP là
### $location = 10; ( ví dụ id của hà nội là 10)
### $gender = 1; ( 1 là giới tính năm )
### hãy viết code để khi load trang lên thẻ select mặc định chọn hà nội và giới tính nam

Bài 3 : 
### cho 1 mảng PHP 👍 
### $locations = array();
### $locations[1] = "bac ninh";
### $locations[2] = "bac giang";
### $locations[3] = "quang ninh";
### $locations[4] = "hai phong";
### $locations[5] = "nam dinh";
### $locations[6] = "thanh hoa";
### $locations[7] = "nghe an";
### $locations[8] = "lao cai";
### $locations[9] = "ha nam";
### $locations[10] = "ha noi";
### dùng vòng lặp foreach để in ra các thẻ option cho thẻ select địa điểm dựa vào mảng bên trên
### sử dụng 2 biến trong PHP là
### $location = 10; ( ví dụ id của hà nội là 10)
### $gender = 1; ( 1 là giới tính năm )
### hãy chọn đúng thẻ option và input giới tính phù hợp với 2 biến trên 