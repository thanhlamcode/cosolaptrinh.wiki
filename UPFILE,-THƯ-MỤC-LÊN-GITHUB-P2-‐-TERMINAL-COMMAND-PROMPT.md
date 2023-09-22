- Trước khi thực hiện việc upfile thì mọi người cần tạo một thư mục gọi là gitignore nhằm mục đích lọc những file rác, không cần thiết như bin, obj, .vs... và đưa lên những file mà mình muốn up lên.

+ Vào GIT, chọn Settings -> Trong Settings chọn Git repository settings -> Kéo xuống sẽ thấy phần gitignore -> Nhấp vào Add

![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/92393845-1898-43d2-b76a-83bbfcc7d778)
![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/4584f393-1cfe-4592-892b-d2fb8a314abb)

+ Mọi người vào thanh Solution sẽ thấy gitignore được thêm vào: 

![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/55ae9293-2545-4a5b-ba51-e0d4adc9bee2)

+ Tiếp tục vào View -> Git Changes -> Double Click vào file gitignore

![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/43367f5d-1e3b-4db2-926f-6926c6b9d464)
![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/bcc6251c-ea24-4eaf-8be5-013e6f0dc631)

+ Kéo xuống và tìm đến phần SQL Server file:
 
![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/abd56ebc-591c-487a-86b9-60f9fd688e8c)

+ Xóa hai file .mdf, .ldf nhằm để nó có thể up lên được github -> Nhấp vào save ignorefile

![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/a9e56972-1eaa-4ed1-a6f9-4fdfd5b5a6b2)
![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/009e8617-3c35-4436-85c0-c9869f430db6)

- Thực hiện upfile: 
+ Nhập git pull origin để cập nhập file từ github về máy (Lưu ý: việc làm này không làm thay đổi hay ghi đè file của mọi người)

![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/fc491676-a648-47b0-840f-550c3868a842)

+ Nhập git branch -r để kiểm tra nhánh:

![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/ed09827b-1f3e-4029-89d2-9ccc9e290427)

+ Nếu muốn up lên nhánh nào thì nhập: git checkout <Tên nhánh>. Ví dụ như làm việc với nhánh ADMIN thì nhập "git checkout ADMIN"

+ Nhập git init (sau này sẽ không cần thực hiện lại nếu không clone một repos khác vào)

![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/346ccacb-c5ac-40cb-85fa-545fce8b1adc)

+ Nhập git status để kiểm tra tình trạng các file, nếu hiện như bên dưới, dòng chữ đỏ tức là các file đã thực hiện chỉnh sửa trên máy bạn so với các file cũ hiện có trong nhánh trên github

![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/3679d8e0-702e-4be7-90c8-0ac4ca29e5fe)

+ Nhập git add <Tên File> (hoặc <Tên Thư Mục>\)

![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/1f045083-995f-4e4b-a6fa-fc29c8bc4a73)

+ Nhập git status để kiểm tra lại tình trạng các file -> Các file màu xanh tức là đã thực hiện thành công git add và đang chờ được commit

![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/365b1644-5cfb-4669-af70-4471553ba256)

+ Nhập git commit -m "Nhập comment vào đây" -> Lưu ý cần nhập cú pháp như đã được hướng dẫn trên wiki.

![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/c9fe1097-adf9-478a-b98c-9b7b2d0a1e68)

+ Bước cuối nhập git push origin <Tên nhánh> -> Nó hiện như hình dưới là OK

![image](https://github.com/thanhlamcode/thanhlamcode/assets/115802360/2d222dd7-0e55-4f2f-af92-91b6507b9101)

Đến đây là kết thúc phần hướng dân về thực hiện UPFILE, THƯ MỤC LÊN GITHUB bằng Terminal của Visual Studio 2022. Xin cảm ơn mọi người đã xem!



