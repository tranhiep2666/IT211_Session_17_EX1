JWT được tạo ra bằng Secret Key A Khi gọi:.signWith(key, SignatureAlgorithm.HS256)
JJWT sẽ:
Tạo Header và Payload.
Dùng Secret Key A để sinh chữ ký số (Signature) bằng thuật toán HS256.
Ghép thành JWT hoàn chỉnh.
Tạo JWT
Ký bằng Secret Key
JWT được gửi cho Client
Client gửi JWT lại cho Server
Server xác minh bằng CHÍNH Secret Key đã dùng để ký