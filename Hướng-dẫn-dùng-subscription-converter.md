## Phiên bản hiện tại hỗ trợ cho app sing-box, clash, surfboard và surge pro
### Sau khi tạo được sub collection trong sub-store. Thực hiện tiếp các bước sau:
#### 1#: Tạo file remote chứa link tới module subscription converter
Ví dụ với phiên bản 1.9.0: `https://github.com/FreedomNodes/substore-tools/releases/download/1.9.0/subscription-converter-1.9.0.js`
![IMG_D45DC8D511F3-1](https://github.com/FreedomNodes/substore-tools/assets/10568426/1b863ac1-0f87-453f-89cd-841dea023daa)

File vừa tạo
![IMG_E895C3758DBA-1](https://github.com/FreedomNodes/substore-tools/assets/10568426/33dffbf1-bbbd-4f59-b7e7-c49e8c81d16a)


> [!NOTE]
> Id của file này sẽ dùng cho bước sau

#### 2#: Tạo file chứa full config cho sing-box
Ở đây ta có thể tạo file remote hoặc local đều được. Có thể dùng config của cá nhân hoặc config mặc định.  
Ví dụ dùng config mặc định thì tạo file như sau:
![IMG_7F6079C11E5C-1](https://github.com/FreedomNodes/substore-tools/assets/10568426/82159310-4f6c-42aa-8ab0-01de243f3ba7)
File local không có nội dung và tạo 1 Script Operator link tới file vừa tạo ở bước 1.  
Link có format là `/api/file/{FILE_ID}#type={TYPE}&source={SOURCE}`. 
Trong đó:  
`{FILE_ID}`: là file id file vừa tạo ở bước 1.                                   
`{TYPE}`: là tên app muốn chuyển đổi. Ở đây ta điền là `sing-box`.                     
`{SOURCE}`: là id của sub collection trong sub-store ta đã tạo từ đầu.                 
Ở ví dụ này thì link sẽ là: `/api/file/subscription-converter#type=sing-box&source=abc`. 

File kết quả
![IMG_B49EA11DB1DE-1](https://github.com/FreedomNodes/substore-tools/assets/10568426/6d7ff640-f344-4e46-8ad2-9c8c9efab9e5)

#### 3#: Copy link vào app để sử dụng
Ấn copy link để lấy link. 
![IMG_B49EA11DB1DE-1](https://github.com/FreedomNodes/substore-tools/assets/10568426/4b2edf46-e3ff-43dd-ab14-6daef2f32bcf)

Vào app sing-box, chọn **New Profile**, điền **Name**, **Type** chọn là **Remote** rồi paste link vào phần **URL**. 
![IMG_8AAFDD930EF4-1](https://github.com/FreedomNodes/substore-tools/assets/10568426/716deb17-22a9-4636-b64c-e6cb6ec6c516)

Thành quả cuối cùng 🎉
![IMG_5188](https://github.com/FreedomNodes/substore-tools/assets/10568426/ee88f867-003d-46cc-bb2e-da698c8c9967)


