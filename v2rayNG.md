Đầu tiên, đảm bảo bạn đã đăng ký một gói nền. Để biết cần đăng ký gói nền nào, hãy liên hệ với bên bán VPN để biết VPN của họ hỗ trợ nền gì.

***

### Tải xuống phần mềm
> Như tôi đã đề cập, hãy ưu tiên tải từ nguồn Github. Bạn vẫn có thể tải v2rayNG từ nguồn Play Store, nhưng một khi có vấn đề gì trong quá trình sử dụng, hãy thử tải xuống từ nguồn Github.

> Sau khi tải xuống phần mềm, hãy cấp đầy đủ quyền mà phần mềm yêu cầu. Có thể bao gồm quyền để sử dụng VPN, quyền được thông báo,...

### Nhập cấu hình
> Thông thường hiện nay bạn sẽ bắt gặp được 2 dạng cấu hình: đó là cấu hình dạng cục bộ và cấu hình dạng trực tuyến (subs, subscription). Chúng ta sẽ đi vào từng dạng cấu hình.

#### Cấu hình dạng cục bộ
> Cấu hỉnh dạng cục bộ là cấu hình khi bạn nhập vào thì sẽ không có sự thay đổi trong suốt quá trình sử dụng. Trừ khi bạn là người tùy chỉnh.

Để sử dụng cấu hình dạng cục bộ, bạn hãy tìm tại nơi cung cấp VPN cho bạn những đoạn mã có dạng như:
> vmess://abc123def...

> vless://abc123def...

> ...

Hãy sao chép toàn bộ những đoạn mã đó, sau đó mở phần mềm v2rayNG lên. Tại góc phía trên màn hình, ấn vào dấu `+` và chọn `Nhập cấu hình từ Clipboard`.

![1000000268](https://github.com/bruksama/psiphon/assets/42836598/afabee86-d5b1-46b5-84a5-2140fcfd353c)

Nếu nhà cung cấp VPN đưa cho bạn một mã `QR`, hãy chọn `Nhập cấu hình từ mã QR` rồi sau đó dùng máy ảnh để quét mã QR đó.

Lúc này tại màn hình chính của phần mềm sẽ xuất hiện những mục gọi là cấu hình mạng.

![1000000270](https://github.com/bruksama/psiphon/assets/42836598/4797adfb-376b-426e-a6a7-f92f98908968)

Bây giờ chúng ta sẽ tiến hành kiểm tra tốc độ phản hồi của cấu hình. Tại màn hình chính của phần mềm, ở góc phía trên bên phải, ấn vào dấu **3 chấm**, chọn `Test HTTP tất cả máy chủ`. Lúc này, ở bên cạnh cấu hình sẽ xuất hiện một con số, đó chính là `url ping` mà tôi đã đề cập trong phần thuật ngữ.

![1000000272](https://github.com/bruksama/psiphon/assets/42836598/c2c4cc28-dfda-4366-8b47-d5618af5db83)

Để kết nối, hãy ấn vào chọn cấu hình có độ trễ phản hồi thấp nhất, sau đó ấn vào nút kết nối ở góc phía dưới màn hình.

![1000000276](https://github.com/bruksama/psiphon/assets/42836598/074f1696-ad9f-4328-89de-aeaf08f35dbd)

Lúc này màn hình sẽ hiện ra trạng thái kết nối của máy chủ.

![1000000278](https://github.com/bruksama/psiphon/assets/42836598/f9663ac6-1bec-4f87-8bd5-706c21346299)

![1000000280](https://github.com/bruksama/psiphon/assets/42836598/2881e8ab-1e3e-4bde-a7af-dfc41881e683)

> Nếu trạng thái kết nối hiện ra như hình là bạn đã kết nối thành công và có thể sử dụng mạng một cách bình thường.

#### Cấu hình dạng trực tuyến
> Cấu hình dạng trực tuyến là cấu hình sẽ luôn thay đổi đồng bộ với sự thay đổi của nhà cung cấp VPN. Những cấu hình này được lưu trữ tại ngay máy chủ của họ, nếu họ có chỉnh sửa gì đến cấu hình thì nó sẽ được nhập vào phần mềm mà không cần phải sao chép và nhập thủ công.

Cấu hình dạng trực tuyến thường có dạng là một liên kết (link) hoặc có dạng

> sub://abc123def...

Cách để nhập cấu hình dạng trực tuyến hoàn toàn giống với dạng cục bộ. Tuy nhiên sau khi nhập xong, bạn sẽ chẳng thấy có gì hiện lên màn hình chính của phần mềm cả. Lúc này bạn hãy ấn vào dấu **3 chấm**, ấn `Cập nhật các gói đăng ký`. Bây giờ trên màn hình sẽ xuất hiện các cấu hình.

Cách sử dụng hoàn toàn tương tự như dạng cục bộ. Sau này, mỗi khi có thông báo từ phía nhà cung cấp, bạn chỉ cần cập nhật gói đăng ký là các cấu hình sẽ tự động được làm mới đồng bộ với cấu hình của nhà cung cấp. Hoặc bạn cũng có thể chọn tự động cập nhật mà tôi sẽ nói ở trong phần [hướng dẫn thiết lập phần mềm](https://github.com/bruksama/psiphon/wiki/3.-C%C3%A1ch-t%C3%B9y-ch%E1%BB%89nh-c%C6%A1-b%E1%BA%A3n).

### Thay đổi sni
> Thông thường, chúng ta sẽ thay đổi sni ở trang chủ nơi các bạn mua VPN rồi đó nhập cấu hình trực tuyến là sẽ sử dụng được ngay. Tuy nhiên nếu các bạn tìm được một cấu hình cục bộ hoặc sử dụng chung với người khác mà muốn thay đổi sni, chúng ta vẫn có thể tự thay đổi thủ công.

Đầu tiên ấn vào biểu tượng cây bút trong mục cấu hình.

![1000000281](https://github.com/bruksama/psiphon/assets/42836598/2a92a7df-ca7d-442a-ad9b-17409de67308)

Lúc này màn hình tùy chỉnh hiện ra, bạn kéo xuống và tìm mục `host`.

![1000000283](https://github.com/bruksama/psiphon/assets/42836598/344c3fff-7b48-4f0a-bd8c-b372c599e64c)

Tại đây bạn có thể thay đổi sni phù hợp với gói nền của bản thân. Để biết phải thay sni nào, bạn có thể hỏi nhà cung cấp VPN hoặc nhờ sự hỗ trợ của những người dùng khác.

**Lưu ý: phải tắt VPN mới có thể thay đổi sni cho cấu hình đang sử dụng**

Sau cùng bạn ấn vào nút dấu `✓` ở góc trên bên phải màn hình để lưu cấu hình và tiến hành kết nối lại.

### allow in secure
> Đối với một số cấu hình có cổng (port) 443, có thể bạn sẽ phải thay đổi thiết lập này mới có thể kết nối được cấu hình.

Để thay đổi, bạn làm tương tự với việc chỉnh sửa sni. Lúc này kéo xuống một tí, bạn sẽ bắt gặp mục tên là `allowInsecure`, ấn vào và chỉnh thành `true` sau đó lưu lại là bạn có thể kết nối được đến cấu hình.

![1000000287](https://github.com/bruksama/psiphon/assets/42836598/5867eebd-df3e-4cc5-99de-fbe5de45f834)
