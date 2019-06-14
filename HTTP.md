# Overview
### Định nghĩa: à một giao thức cho phép tìm nạp các tài nguyên, là nền tảng của bất kỳ trao đổi dữ liệu nào trên Web.
### Các Components của  HTTP-based systems:
- Client: the user-agent
- The Web server:
- Proxy: 
```
caching (Bộ nhớ đệm) 
filtering (lọc)
load balancing (cân bằng tải)
authentication (xác thực)
logging (log, ghi nhật ký, lưu lịch sử)
```
### Các cơ bản khác:
- HTTP is simple: thiết kế đơn giản
- HTTP is extensible: thiết kế dễ mở rộng, thử nghiệm
- HTTP is stateless, but not sessionless: không có trạng thái, nhưng không không có session. 
- HTTP and connections: dựa trên tiêu chuẩn TCP để kết nối.

### HTTP có thể điều khiển được những gì
- Caching: proxy và client sẽ có cache đếm thời gian.
- Origin constraint: Chỉ có page có cùng origin mới có thể access, các HTTP headers trợ giúp.
- Authentication: thường đươc sử dụng provided(cung cấp)HTTP, hoặc www-authenticate, headers giống nguồn, hoặc cài đặt session riêng bằng dùng HTTP cookies. 
- Proxy and tunnedling(đường hầm): Servers or clients thường dấu IP address. HTTP requests then go through proxies to cross this network barrier. Not all proxies are HTTP proxies.
- Sessions: Sử dụng HTTPcookies.

### HTTP flow
- Open TCP connection
- Gửi HTTP message
- Read the response sent by the server
- Close hoặc re-use for another requests.

### HTTP Message
- Requests: Method, Path, version of the protocol, headers
- Responses: version of the protocol, Status code, Status message, headers.

### Syntax of Uniform Resource Identifiers (URIs)
- Scheme or protocol : http://
- Authority : www.example.com
- Port: :80
- Path: /path/to/myfile.html
- Query: ?key1=value1&key2=value2
- Fragment: #SomewhereInTheDocument



