## Môi trường
- Ubuntu 16.04 LTS hoặc bất cứ linux distro nào
- [ Cài đặt môi trường](https://gorails.com/setup/ubuntu/16.04) (Rails, nodejs,...)

## 1. Clone code
```
git clone https://github.com/sangpt/moitruong
```

Hiện tại code ở nhánh develop đang là code mới nhất, lấy code từ nhánh này về
```
cd moitruong
git fetch origin develop:develop
git checkout develop
```

## 2. Cài đặt gem, db, environtment variable
```
bundle install
```