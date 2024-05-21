## Phiên bản hiện tại hỗ trợ cho app surge pro
### Sau khi tạo được sub collection trong sub-store. Thực hiện tiếp các bước sau:
#### 1#: Tạo file remote chứa link tới module subscription converter
Ví dụ với phiên bản 1.11.0: `https://github.com/FreedomNodes/substore-tools/releases/download/1.11.0/subscription-converter-1.11.0.js`
![IMG_D45DC8D511F3-1](https://github.com/FreedomNodes/substore-tools/assets/10568426/1b863ac1-0f87-453f-89cd-841dea023daa)

File vừa tạo
![IMG_E895C3758DBA-1](https://github.com/FreedomNodes/substore-tools/assets/10568426/33dffbf1-bbbd-4f59-b7e7-c49e8c81d16a)


> [!NOTE]
> Id của file này sẽ dùng cho bước sau

#### 2#: Tạo file chứa full config cho surge
Ở đây ta có thể tạo file remote hoặc local đều được. Có thể dùng config của cá nhân hoặc config mặc định.  
Ví dụ dùng config cá nhân:
![image](https://github.com/FreedomNodes/substore-tools/assets/10568426/2c72c02a-28e2-4ca9-9628-d0b0a55a1fcc)

File remote với link dẫn tới config và tạo 1 Script Operator link tới file vừa tạo ở bước 1.  
Link có format là `/api/file/{FILE_ID}#type={TYPE}`. 
Trong đó:  
`{FILE_ID}`: là file id file vừa tạo ở bước 1.                                   
`{TYPE}`: là tên app muốn chuyển đổi. Ở đây ta điền là `surge`.                                  
Ở ví dụ này thì link sẽ là: `/api/file/subscription-converter#type=surge`. 

File kết quả
![image](https://github.com/FreedomNodes/substore-tools/assets/10568426/262be1b3-dea3-4bc3-92be-88790d97ccb0)


#### 3#: Tạo file config proxy group
Tạo file local với id là `proxy_group_config` với nội dung theo format sau
```yaml
default:
  timeout: 5
Final Policy:
  type: select
  proxies:
    - Proxy
    - DIRECT
Proxy:
  type: select
  proxies:
    - 🇻🇳 Viet Nam
    - 🇭🇰 Hong Kong
🇻🇳 Viet Nam:
  type: smart
  regex: /🇻🇳/
  sources: [groups]
  hidden: true
🇭🇰 Hong Kong:
  type: smart
  regex: /🇭🇰/
  sources: [groups]
  hidden: true
```
![image](https://github.com/FreedomNodes/substore-tools/assets/10568426/84930585-c598-44dc-8a6c-b0c606bf5e36)
Với cấu trúc như trên ta sẽ có 4 proxy group. Trong đó:   
`Final Policy`: là tên proxy group muốn tạo.    
`type`: là loại proxy group, có thể là `select`, `url-test`, `load-banlance`, `fallback` hoặc `smart`.  
`proxies`: danh sách proxy trong proxy group.      
`sources`: danh sách collection hoặc subscription.    
`regex`: regex để filter sources.    
`hidden`: tham số ẩn proxy group.   

> [!NOTE]
> Lưu ý là file config cá nhân nên phù hợp với các group name đã tạo trong file config ở trên **(nếu có)**

#### 4#: Copy link vào app để sử dụng
Ấn copy link để lấy link. 
![image](https://github.com/FreedomNodes/substore-tools/assets/10568426/57890090-0b42-4fa3-ae99-07fe2869e619)

Vào app surge pro, chọn **Download Profile from URL**, rồi paste link vào phần **URL**. 

Thành quả cuối cùng 🎉
![image](https://github.com/FreedomNodes/substore-tools/assets/10568426/f825a972-2c1b-4a0f-9005-d37ecb8a11c3)


