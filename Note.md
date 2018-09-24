## Today
* Trả lời mail của Thầy Trung
* Nghiên cứu cách apply smart contracts vào thương mại điện tử
* Tìm xem có code nào về thương mại điện tử không
## Bài toán
* Chỉ quản lý việc truy xuất nguồn gốc của thực phẩm, chứ không quản lý vận hành cả chuỗi cung ứng
* 24-25/09: Code web để có thể clear được bài toán

## Nghiệp vụ bài toán
### Quy trình của bài toán
* Sản xuất -> Vận chuyển -> Phân phối -> Bán lẻ -> Tiêu dùng
* Người sản xuất sẽ là người nhập các thông tin về sản phẩm
### Tác nhân tham gia hệ thống
* Đơn vị sản xuất
* Đơn vị vận chuyển
* Đơn vị phân phối
* Đơn vị bán lẻ
### Phân tích nghiệp vụ
* Nhà quản lý chuỗi sẽ tạo tài khoản cho các tác nhân tham gia vào hệ thống

## Thiết kế hệ thống
### Goods
* id
* name
* dsc
### AssetTracker
* mapping(id => mapping(uint => string)) Đơn vị sản xuất
* mapping(id => mapping(uint => string)) Đơn vị vận chuyển
* mapping(id => mapping(uint => string)) Đơn vị phân phối
* mapping(id => mapping(uint => string)) Đơn vị bán lẻ
### Phần code admin
* API: sử dụng nodejs
* DB: MySQL
  * ORM: https://github.com/dresende/node-orm2
> Sử dụng docker để deploy mysql + phpadmin
* Admin: https://github.com/akveo/ngx-admin
#### Thiết kể data base
#### Sử dụng ng-admin để code thằng admin

## Code
* https://github.com/Laracommerce/laracom
* https://github.com/Laracommerce/laracom
## Tài liệu tham khảo
* https://www.quora.com/How-can-blockchain-smart-contracts-be-used-in-e-commerce
* https://medium.com/@fabiojose/build-a-smart-contract-to-sell-goods-6cf73609d25
* https://medium.com/coinmonks/ethereum-land-marketplace-dapp-tutorial-part-1-create-and-deploy-a-smart-contract-351bc0d62be2
* https://media.consensys.net/the-purchase-and-sale-of-real-property-on-ethereum-55bdc289a7b5
* https://medium.com/coinmonks/smart-contracts-how-to-transfer-ether-ba464ec005c6

## Truy xuất ngồn gốc thực phẩm
* https://dzone.com/articles/implementing-a-simple-smart-contract-for-asset-tra
* https://www.youtube.com/watch?v=_xRfPqWjg24
* https://ichecksale.com/bai-viet/cong-nghe-blockchain-ung-dung-trong-truy-xuat-nguon-goc-nong-san-nhu-the-nao-39434
