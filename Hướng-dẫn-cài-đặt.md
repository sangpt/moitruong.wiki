## Môi trường
- Ubuntu 16.04 LTS hoặc bất cứ linux distro nào
- [ Cài đặt môi trường](https://gorails.com/setup/ubuntu/16.04) (Rails, nodejs,...)

## 1. Clone code
```bash
git clone https://github.com/sangpt/moitruong
```

Hiện tại code ở nhánh develop đang là code mới nhất, lấy code từ nhánh này về
```
cd moitruong
git fetch origin develop:develop
git checkout develop
```

## 2. Cài đặt các thư viện
- Cài đặt gem
```
bundle install
```

- Cài đặt database
```
cp config/database.c9.yml config/database.yml
```
Chạy lệnh trên, sau đó vào file `config/databse.yml` sửa các thông số như host, password,... để kết nối đến database

- Cài đặt biến môi trường
```
bundle exec figaro install
```
Chạy xong sẽ tự động tạo file `config/application.yml`, thêm biến môi trường ở đây

## 3. Chạy server
```
sudo rails s -p 80 -b 0.0.0.0
```
Nếu không muốn server bị tắt khi logout thì thêm option -d

## 4. Config mail (optional)
- Copy đoạn code dưới đây rồi tùy biến để config gửi mail bằng smtp
```ruby
config.action_mailer.default_options = {from: 'no-reply@example.com'}
config.action_mailer.default_url_options = { host: 'http://airsense.vn' }
config.action_mailer.delivery_method = :smtp
config.action_mailer.perform_deliveries = true
config.action_mailer.raise_delivery_errors = true
config.action_mailer.default :charset => "utf-8"
```

Nếu có thêm vấn đề gì có thể tạo thêm issue, em sẽ vào xem.