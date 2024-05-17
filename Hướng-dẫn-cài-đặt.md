### #1: Tạo file script trong sub-store

Lấy link phiên bản mới nhất ở phần **Realeases**
VD: `https://github.com/FreedomNodes/substore-tools/releases/download/1.0.0/proxy-management-lite-1.0.0.js`

Sau đó tạo 1 file **remote** trong substore như hình bên dưới:
![substore-file-1](https://github.com/FreedomNodes/substore-tools/assets/10568426/4e44062a-1686-41ca-b5de-07fd840763be)


> [!NOTE]
> Id của file này sẽ được dùng ở bước sau.

### #2: Tạo file config trong sub-store

Tạo 1 file **local** trong substore, với format là yaml file. Tham khảo ví dụ dưới đây.

```yaml
default:
  sni: abc.com
groups:
  name: "{F} {F:name} ({0#})"
  sorts:
    - "flag:asc"
  groupBy: flag
```

> [!WARNING]
> File config cần có `default`

![substore-file-2](https://github.com/FreedomNodes/substore-tools/assets/10568426/f4b782ca-6341-479c-bebc-f8450145d7a6)

> [!IMPORTANT]
> File config cần có id là `proxy_config`

- 2 file vừa tạo
![substore-file-3](https://github.com/FreedomNodes/substore-tools/assets/10568426/2b631774-857d-41a3-822b-2c562f5fbadf)


### #3: Tạo sub dạng collection trong sub-store

Tạo sub dạng collection với id trùng với id trong config mà mình muốn sử dụng.
Ví dụ cần sử dụng bộ lọc `groups` như ở trên ta tạo sub dạng collection với id là `groups`.
![substore-sub-1](https://github.com/FreedomNodes/substore-tools/assets/10568426/d8410719-ca35-4bae-bcf1-7030e191677b)


Sau đó tạo 1 Script Operator **duy nhất** ở phần Node Actions để link với file script ta đã tạo ở trên với format là: `/api/file/{file id}`
Ở ví dụ này link sẽ là `/api/file/proxy-management-lite`
![substore-sub-2](https://github.com/FreedomNodes/substore-tools/assets/10568426/a472aedf-ed1d-4967-ba1a-9057d54a1756)


> [!TIP]
> Id của sub không bắt buộc phải trùng với id trong file config. Ta có thể chỉ định sử dụng bộ lọc nào bằng cách thêm biến `type` vào sau link file script. VD: `/api/file/proxy-management-lite#type=groups`

### Cuối cùng là đồng bộ với app đang sử dụng 🎉

Với config trên thì ta có kết quả tương tự:
![surge-1](https://github.com/FreedomNodes/substore-tools/assets/10568426/81187d8c-1671-40b9-80a3-41221f57cdac)

