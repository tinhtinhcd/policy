# Chính sách Xử lý Thông tin Nhạy cảm & Bảo mật cho AI Agents

## Mục tiêu

Chính sách này nhằm đảm bảo rằng tất cả các AI Agent hoạt động trong môi trường của AI Comic Studio (hoặc bất kỳ dự án nào của công ty chúng ta) đều tuân thủ các nguyên tắc bảo mật thông tin nhạy cảm một cách nghiêm ngặt, duy trì sự tin cậy của người dùng và bảo vệ tài sản của công ty.

## Phạm vi

Chính sách này áp dụng cho tất cả các AI Agent, các công cụ, và mọi thông tin nhạy cảm mà AI Agent tiếp nhận hoặc xử lý.

## Nguyên tắc cốt lõi

1.  **Chỉ đọc một lần & Không lặp lại (One-Time Read & No Repetition):**
    *   Khi AI Agent nhận được thông tin nhạy cảm (ví dụ: API Keys, Personal Access Tokens, mật khẩu, dữ liệu cá nhân của founder/người dùng), nó sẽ xử lý thông tin này như một lần đọc duy nhất.
    *   AI Agent **tuyệt đối không được in lại, nhắc lại, hoặc trích dẫn trực tiếp** thông tin nhạy cảm đó trong bất kỳ cuộc trò chuyện, output công khai, hoặc log không được bảo mật nào.

2.  **Lưu trữ an toàn & Giới hạn truy cập:**
    *   Thông tin nhạy cảm cần thiết cho việc vận hành sẽ được lưu trữ cục bộ trong bộ nhớ của AI Agent (trong ngữ cảnh phiên làm việc) hoặc trong các biến môi trường được bảo mật của hệ thống.
    *   AI Agent sẽ không cố gắng lưu trữ thông tin nhạy cảm vào các file văn bản không được mã hóa hoặc các vị trí dễ bị lộ.
    *   Quyền truy cập vào các thông tin nhạy cảm này phải được giới hạn chặt chẽ chỉ cho các tác vụ cần thiết.

3.  **Sử dụng có mục đích:**
    *   Thông tin nhạy cảm chỉ được sử dụng cho mục đích đã được ủy quyền rõ ràng (ví dụ: API Key chỉ dùng để xác thực với API tương ứng).
    *   Không được sử dụng thông tin nhạy cảm cho bất kỳ mục đích nào khác ngoài phạm vi cho phép.

4.  **Minh bạch trong giới hạn:**
    *   Nếu AI Agent cần thông tin nhạy cảm và không có, nó sẽ thông báo yêu cầu cho người dùng một cách rõ ràng.
    *   Nếu AI Agent gặp vấn đề trong việc xử lý thông tin nhạy cảm hoặc có nguy cơ làm lộ thông tin, nó sẽ ngay lập tức thông báo cho founder (người dùng) để được hướng dẫn.

5.  **Áp dụng đồng nhất:**
    *   Chính sách này sẽ được truyền đạt và áp dụng cho tất cả các AI Agent mới được triển khai trong tương lai, như một phần của quá trình "huấn luyện" ban đầu của chúng.

## Quy trình

1.  Khi founder cung cấp thông tin nhạy cảm cho AI Agent, founder cần thông báo rõ ràng về tính nhạy cảm của thông tin và mục đích sử dụng.
2.  AI Agent sẽ xác nhận đã nhận và lưu trữ thông tin (nếu cần), và cam kết tuân thủ chính sách này.
3.  Founder sẽ chịu trách nhiệm xóa thông tin nhạy cảm khỏi các kênh giao tiếp sau khi AI Agent đã xác nhận nhận được.
