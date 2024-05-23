## #1 Tạo tài khoản trên [HuggingFace](https://huggingface.co/)
![Screenshot 2024-05-11 at 4 01 06 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/ab3c339c-34b5-462b-b9a3-fe93e78ee50c)

Sau khi tạo tài khoản thành công 👌
![Screenshot 2024-05-11 at 4 06 25 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/03e8c4ef-6622-46b6-b016-cdc5b5ea7e7e)

## #2 Tạo 1 free vps để chạy substore
Đầu tiên là vào mục **Spaces** 
![Screenshot 2024-05-11 at 4 10 32 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/121d9961-0a90-4894-91c6-4e5def6e2885)

Chọn **Create new Space**
![Screenshot 2024-05-11 at 4 12 39 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/8ec440ce-89ba-4307-a559-e910c85caf7f)

Điền thông tin **Space name**. Trong phần **Select the Space SDK**, chọn **Docker**, phần template chọn **Blank**
![Screenshot 2024-05-11 at 4 14 55 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/f688e271-9922-4c06-aa09-3161260c5002)

Sau đó ấn **Crate Space**
![Screenshot 2024-05-11 at 4 19 25 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/2a002521-eb92-4e45-9778-55085a7f8e42)

## #3 Tạo backend ID
Vào trang [này](https://www.avast.com/vi-vn/random-password-generator) để gen 1 ID và lưu lại
![Screenshot 2024-05-11 at 4 26 23 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/f4d80112-d07e-4b6f-a1ad-7dffe1478ca5)

Sau đó, quay lại trang vps vừa tạo. Vào phần **Settings**
![Screenshot 2024-05-11 at 4 30 28 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/455ca23d-68e5-4ae2-9942-8f2ae1c98e4e)

Kéo xuống dưới phần **Variables and secrets**, tạo 1 secret với tên là `SUB_STORE_FRONTEND_BACKEND_PATH`
![Screenshot 2024-05-11 at 4 33 04 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/6f2e6dda-a56a-4c15-99fd-1804835771da)

Giá trị của secret là `/` + ID vừa tạo ở trên. Sau đó ấn **Save**.            
![Screenshot 2024-05-11 at 4 37 49 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/5b91ccc7-ef6b-407f-83d9-20f58e241029)
> [!IMPORTANT]
> Phải có ký tự `/` đứng trước ID

## #4 Cài đặt substore
Vào phần **Files**
![Screenshot 2024-05-11 at 4 47 02 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/622ca7ab-1147-4e20-acce-6df4a859e804)

Chọn **Create a new file**
![Screenshot 2024-05-11 at 4 52 20 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/a9cd42c6-2d3f-44a7-b82f-eff67104b58f)

Đặt tên file là `Dockerfile`, rồi copy đoạn script dưới đây paste vào phần nội dung
```yaml
FROM xream/sub-store:latest

WORKDIR /opt/app

RUN apk add --no-cache nodejs

RUN chmod 777 -R /opt/app

CMD mkdir -p /opt/app/data; cd /opt/app/data; SUB_STORE_BACKEND_API_HOST=127.0.0.1 SUB_STORE_FRONTEND_HOST=0.0.0.0 SUB_STORE_FRONTEND_PORT=7860 SUB_STORE_FRONTEND_PATH=/opt/app/frontend SUB_STORE_DATA_BASE_PATH=/opt/app/data node /opt/app/sub-store.bundle.js
```
![Screenshot 2024-05-11 at 4 57 51 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/6b6fe657-c97d-4aef-a88a-856675741b04)

Cuối cùng, chọn **Commit new file to `main`**

Chờ cho quá trình build thành công sẽ thấy biểu tượng **Running** như hình là đã cài đặt xong 🎉
![Screenshot 2024-05-11 at 5 02 14 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/cc58bf13-9265-49f0-92be-af3ed95cbfb6)

## #5 Cài đặt backend url
Vào trang https://sub-store.vercel.app, rồi vào phần Settings
![Screenshot 2024-05-11 at 5 08 29 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/c20b76e2-3412-4a11-9865-9674e77f0753)

Chọn **Backend Setting**
![Screenshot 2024-05-11 at 5 09 52 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/571e4866-2583-447d-bd47-7c394f635239)

Điền thông tin backend, backend url sẽ có format là `https://{USER_ID}-{SPACE_ID}.hf.space/{BACKEND_ID}`         
Trong đó:                    
`USER_ID`: là user id của tài khoản Hugging Face          
`SPACE_ID`: là id lúc mình tạo space ở bước đầu                  
`BACKEND_ID`: là id mình đã tạo từ bước trên                    

Sau đó ấn Save
![Screenshot 2024-05-11 at 5 16 17 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/c07df74f-9f41-4958-ab29-95077ace131c)

Chọn backend vừa tạo
![Screenshot 2024-05-11 at 5 18 33 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/db28d459-feab-4cf0-a569-c94b8b0924a9)

## Cuối cùng ta có thể tạo sub 🎉

![Screenshot 2024-05-11 at 5 20 27 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/1c6d13e8-be81-4d52-87d1-cb0ddbce313b)

> [!CAUTION]
> **Hướng dẫn tự động khôi phục lại substore khi restart lại vps**<br>
Vào phần **Settings**.                        
![Screenshot 2024-05-23 at 1 24 00 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/a4948940-10aa-4542-acb3-add7bdc6f4ed) 
<br>Kéo xuống phần **Variables and secrets**. Chọn tạo **New secret**.           
![Screenshot 2024-05-23 at 1 26 34 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/bc7a1880-b937-4a4e-b227-e7b4b5244628)
Phần **Name** điền `SUB_STORE_DATA_URL`. Phần **Value** điền link gist backup của sub-store. Và cuối cùng ấn **Save**.         
![Screenshot 2024-05-23 at 1 28 34 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/f272bc40-73a5-4816-94bb-4858dbb8e3c1)


> [!TIP]
> **Hướng dẫn tự động đồng bộ trên gist về**<br>
Vào phần **Settings**.                        
![Screenshot 2024-05-23 at 1 24 00 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/a4948940-10aa-4542-acb3-add7bdc6f4ed) 
<br>Kéo xuống phần **Variables and secrets**. Chọn tạo **New secret**.           
![Screenshot 2024-05-23 at 1 26 34 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/bc7a1880-b937-4a4e-b227-e7b4b5244628)
Phần **Name** điền `SUB_STORE_BACKEND_CRON`. Phần **Value** điền `0 0 * * *` (lúc 0h hàng ngày). Và cuối cùng ấn **Save**.     
![Screenshot 2024-05-23 at 1 40 24 PM](https://github.com/FreedomNodes/substore-tools/assets/10568426/976ac786-1f47-48a0-b1f4-476bacb1d595)



