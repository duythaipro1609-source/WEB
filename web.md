# Báo cáo về phần WEB tuần 1 
## Kiến trúc ứng dụng web
### Frontend 
Là phần thân thiện với người dùng, các nút thiết kế trong 1 giao diện web người dùng đều được tạo ra bởi những dòng code trong Frontend
### Backend
Là phần phía sau của một web, vùng để xử lí các thông tin logic và dữ liệu phía Server
### Web App
là ứng dụng dạng trang web, thành phần của nó chứa backend và frontend
### Web server 
Là server dùng để xử lí lưu lượng request, response, nằm giữa Backend và Frontend. 
### Kiến trúc trong web 
```mermaid
flowchart TD
    C["CLIENT<br/>Frontend (React.js / Next.js)"]

    subgraph Server["SERVER SIDE"]
        W["Web Server"]

        subgraph Backend["Backend Application"]
            A["API Endpoint"]
            B["Business Logic"]
            A --> B
        end

        W --> A
    end

    D[("Database")]

    C -->|HTTP Request| W
    W -->|HTTP Response| C
    B <-->|Read / Write Data| D

    style C fill:#2563eb,color:#fff
    style W fill:#7c3aed,color:#fff
    style A fill:#0f766e,color:#fff
    style B fill:#0f766e,color:#fff
    style D fill:#b45309,color:#fff
```
### Một số thành phần cụ thể trong web 
#### React 
Là một thư viện của JAVA hỗ trợ trong việc xây dựng Frontend 
#### Next js
Là framwork của frontend
#### FAST API 
Là framework của backend 
#### API 
là nơi mà frontend và backend giao tiếp với nhau, vì lí do bảo mật nên 2 thành phần trên không được trực tiếp nối với nhau, nên phải thông qua thành phần thứ 3. 
#### Một số web server 
Nginx , Uvicorn ( web server hỗ trợ cho Python). 
#### ASGI 
Là một chuẩn giao tiếp giữa web server và backend
## Mô hình OSI (Open Systems Interconnection)
### 1. Khái niệm
OSI là mô hình tham chiếu mô tả quá trình giao tiếp và truyền dữ liệu giữa các hệ thống thông qua mạng.
Mô hình OSI chia quá trình giao tiếp thành 7 tầng.
Mỗi tầng đảm nhận một chức năng riêng, cung cấp dịch vụ
cho tầng trên và sử dụng dịch vụ của tầng dưới.
Việc phân chia thành các tầng giúp hệ thống dễ phát triển,
bảo trì, mở rộng và xác định lỗi trong quá trình giao tiếp mạng.
### 2. Các tầng trong mô hình OSI

```mermaid
flowchart TD
    L7["Layer 7: Application<br/>HTTP, HTTPS, FTP, DNS, SMTP"]
    L6["Layer 6: Presentation<br/>Encoding, Encryption, Compression"]
    L5["Layer 5: Session<br/>Session Management"]
    L4["Layer 4: Transport<br/>TCP, UDP"]
    L3["Layer 3: Network<br/>IP, ICMP"]
    L2["Layer 2: Data Link<br/>MAC, Ethernet Frames"]
    L1["Layer 1: Physical<br/>Bits, Signals, Cables"]

    L7 <--> L6
    L6 <--> L5
    L5 <--> L4
    L4 <--> L3
    L3 <--> L2
    L2 <--> L1

    style L7 fill:#7c3aed,color:#fff
    style L6 fill:#9333ea,color:#fff
    style L5 fill:#2563eb,color:#fff
    style L4 fill:#0891b2,color:#fff
    style L3 fill:#059669,color:#fff
    style L2 fill:#d97706,color:#fff
    style L1 fill:#dc2626,color:#fff
```
#### Chức năng của từng tầng 
Tầng 7: là tầng ứng dụng 
Tầng 6 Là tầng trình bày dưới dạng ngôn ngữ máy 
Tầng 5: 
Tầng 4: Xác định nền tảng nào cho vận chuyển dữ liệu (TCP,UDP)
Tầng 3: Gán địa chỉ IP và định tuyến 
Tầng 2: Truyền dữ liệu giữa các thiết bị cùng mạng 
Tầng 1: Tầng vật lí 
## HTTP Prototols 
Là giao thức quy định sự giao tiếp giữa client và server trong trang web.
### Thành phần của HTTP Protocols
#### HTTP REQUEST
1. Request line 
Với các request như GET, POST, PUT, PATCH, DELETE 
2. Header (Tiêu đề)
Host: example.com
User-Agent: Chrome
Accept: application/json
Nơi chứa các thôgn tin về CLient, Server và định dạng dữ liệu mà mình mong muốn 
3. Back line 
4. Body 
Được viết dưới dạng Json, chứa dữ liệu gửi lên SERVER, thường xuất hiện trong POST hoặc PUT
#### HTTP RESPONSE 
1. STATUS (Dòng trạng thái)
HTTP/1.1 {Trạng thái mã hóa bằng số} OK
200	OK – Thành công
201	Created – Tạo thành công
301	Moved Permanently – Chuyển hướng vĩnh viễn
400	Bad Request – Request không hợp lệ
401	Unauthorized – Chưa xác thực
403	Forbidden – Không có quyền truy cập
404	Not Found – Không tìm thấy
500	Internal Server Error – Lỗi Server
2. Header 
Content-Type: application/json
Content-Length: 45 
Mô ta dữ liệu mà server trả về
3. Body 
Chứa nội dung phản hồi 
VD: {
  "message": "Hello Thai!"
}
#### Mở rộng về HTTPS 
Là HTTP được bảo vệ bằng TLS, giúp mã hóa dữ liệu trên đường tuyền, xác thực SERVER và đảm bảo tính toàn vẹn dữ liệu 
### Sự giao tiếp giữa BACKEND và FRONTEND 
Mỗi lượt tương tác của người dùng trên giao diện ứng dụng (FRONTEND), thì FRONTEND gửi 1 HTTP request về cho BACKEND xử lí. Rồi Backend sẽ gửi 1 HTTP Response
### WEB SOCKET
Là dịch vụ cho phép client và server giao tiếp liên tục với nhau mà không cần phải gửi request. 
### Quy trình hoạt động với web socket
1. Client gửi HTTP Upgrade Request đến endpoint /ws.
2. Uvicorn tiếp nhận yêu cầu kết nối.
3. Backend kiểm tra và chấp nhận kết nối.
4. Server trả về 101 Switching Protocols.
5. Kết nối WebSocket được thiết lập.
6. Client và Server trao đổi dữ liệu thông qua WebSocket Frame.
7. Kết nối được duy trì cho đến khi một trong hai phía đóng kết nối hoặc kết nối bị gián đoạn
## Authenication
### STATEFULL AUTHENICATION 
Stateful Authentication là cơ chế xác thực trong đó Server
lưu trữ trạng thái phiên đăng nhập của người dùng (Session State).

Sau khi người dùng đăng nhập thành công, Server tạo một Session ID
duy nhất, lưu thông tin phiên đăng nhập và gửi Session ID về Browser
thông qua HTTP Response.

Browser lưu Session ID trong Cookie và tự động gửi lại trong
các HTTP Request phù hợp tiếp theo.

Server sử dụng Session ID để tra cứu thông tin phiên đăng nhập, từ đó xác định danh tính của người dùng.
### Sơ đồ hoạt động 
```mermaid
sequenceDiagram
    participant C as CLIENT
    participant S as SERVER
    participant D as DATABASE

    C->>S: POST /login (Tên đăng nhập + Mật khẩu)
    S->>D: Tìm kiếm tài khoản người dùng
    D-->>S: Thông tin tài khoản + Password Hash
    S->>S: Kiểm tra mật khẩu

    alt Thông tin đăng nhập hợp lệ
        S->>S: Tạo Session ID
        S->>D: Lưu Session ID và User ID
        D-->>S: Lưu Session thành công
        S-->>C: HTTP 200 OK + Set-Cookie (Session ID)
    else Thông tin đăng nhập không hợp lệ
        S-->>C: HTTP 401 Unauthorized
    end
```

### Stateless Authentication
Stateless Authentication là cơ chế xác thực trong đó Server
không cần lưu trữ trạng thái phiên đăng nhập của từng người dùng.

Sau khi người dùng đăng nhập thành công, Server tạo một Token
chứa thông tin định danh người dùng và ký Token bằng khóa mật mã.

Một phương pháp phổ biến của Stateless Authentication là sử dụng
JWT (JSON Web Token).

Server gửi JWT về Browser thông qua HTTP Response.
Browser có thể lưu JWT trong Cookie và tự động gửi lại
trong các HTTP Request phù hợp tiếp theo.

Server xác minh chữ ký, thời hạn và các thông tin bên trong JWT
để xác định danh tính người dùng mà không cần tra cứu Session Store
#### Sơ đồ hoạt động
```mermaid
sequenceDiagram
    participant C as CLIENT (BROWSER)
    participant B as BACKEND
    participant D as DATABASE

    C->>B: POST /login (Tên đăng nhập + Mật khẩu)
    B->>D: Tìm kiếm tài khoản người dùng
    D-->>B: Thông tin tài khoản + Password Hash
    B->>B: Kiểm tra mật khẩu

    alt Thông tin đăng nhập hợp lệ
        B->>B: Tạo và ký JWT
        Note over B: User ID + Quyền hạn + Thời hạn
        B-->>C: HTTP 200 OK + Set-Cookie (JWT)
    else Thông tin đăng nhập không hợp lệ
        B-->>C: HTTP 401 Unauthorized
    end
```
#### Thành phần của khóa JWT (JSON WEB TOKEN)
JWT được ký thông thường gồm 3 thành phần:
1. Header (Tiêu đề)
 Chứa thông tin về loại Token và thuật toán ký.
{
    "alg": "HS256",
    "typ": "JWT"
}
2. Payload (Nội dung)
 Chứa thông tin định danh người dùng, quyền hạn
     và thời hạn hiệu lực của Token.
{
    "user_id": 1,
    "username": "student",
    "role": "user",
    "exp": 1796600000
}
3. Signature (Chữ ký)
 Được tạo từ Header, Payload và khóa mật mã.
HMACSHA256(

　Base64URL(Header) + "." +

　Base64URL(Payload),

　Secret Key

)
## Một số vấn đề bảo mật 
### Các rủi ro bảo mật HTTP và ứng dụng Web
#### Nghe lén (Eavesdropping)
HTTP thông thường không mã hóa dữ liệu trên đường truyền.Vì vậy, kẻ tấn công có thể đọc được thông tin như mật khẩu, tin nhắn hoặc Cookie nếu chặn được dữ liệu truyền qua mạng.
Khắc phục: Sử dụng HTTPS để mã hóa dữ liệu bằng TLS.
#### Tấn công trung gian (Man-in-the-Middle - MITM)
Vì trong giao tiếp, có một vùng giao tiếp giữa Backend và Frontend, kẻ tấn công can thiệp vào quá trình giao tiếp giữa Client và Server.
Khắc phục: Sử dụng HTTPS và xác minh chứng chỉ Server.
#### Chèn mã độc (Cross-Site Scripting - XSS)
Khi xây dựng web bằng JAVA, vì cách lập trình đặc thù của ngôn ngữ, kẻ tấn công chèn mã JavaScript độc hại vào trang web.
Khắc phục : Kiểm soát dữ liệu đầu vào, mã hóa dữ liệu
#### Tấn công từ chối dịch vụ (DDoS)
Việc xử lí một lượng lớn lưu lượng request là vấn đề khó. Kẻ tấn công sử dụng nhiều nguồn để tạo lưu lượng lớn  nhằm làm quá tải Server hoặc đường truyền mạng.
Khắc phục: Giới hạn tốc độ Request của mỗi cá nhân (Rate Limiting) và sử dụng hệ thống chống DDoS.
### Các rủi ro bảo mật WebSocket
#### Nghe lén dữ liệu
 Giao thức ws:// không mã hóa dữ liệu trên đường truyền, nên kẻ tấn công có thể đọc hoặc can thiệp vào nội dung trao đổi giữa Client và Server.
Phòng tránh: Sử dụng wss:// để bảo vệ kết nối bằng TLS.
#### Kết nối trái phép (Unauthorized Connection)
Kẻ tấn công có thể thiết lập kết nối WebSocket nếu  Backend không kiểm tra danh tính và quyền truy cập.
Phòng tránh: Xác thực người dùng khi thiết lập kết nối
  và kiểm tra quyền khi xử lý Message.
#### Làm quá tải Server (WebSocket Flooding)
Giống như DDOS, Kẻ tấn công tạo quá nhiều kết nối hoặc gửi quá nhiều Message thông qua kết nối WebSocket. Việc này sẽ làm tiêu tốn RAM, CPU và tài nguyên của Server.
Phòng tránh: Giới hạn số lượng kết nối, tốc độ gửi và kích thước Message.
