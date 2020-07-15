Bước 0: Có một project Rails (Rails 5.2 hoặc Rails 6 đều đc)
  - `carrierwave` là một gem giúp hỗ trợ upload hình ảnh, video, mp3 ...

Bước 1: Cài đặt gem [`carrierwave`](https://github.com/carrierwaveuploader/carrierwave)
  - Vào trong `gemfile`, thêm 1 dòng để add gem
    ```ruby
    gem 'carrierwave', '~> 2.0'
    ```
  - Install gem bằng cách chạy lệnh `bundle` hoặc `bundle install`


Bước 2: Tạo 1 uploader (về cơ bản là 1 class đặc biệt hỗ trợ cho việc upload)
  - Tạo một uploader
    ```ruby
    rails generate uploader Image
    # File này sẽ được tạo ra ở app/uploaders/image_uploader.rb
    ```
  - Mở file sẽ thấy code bên dưới
    ```ruby
    class AvatarUploader < CarrierWave::Uploader::Base
       storage :file # nếu để file thì ảnh được upload sẽ được lưu tại máy, nằm trong thư mục `/public`
    end
    ```
Bước 3: Cấu hình để uploader làm việc với 1 model
  - Tạo 1 column mới cho 1 model để lưu link file được upload
    ```bash
     # Giả sử ta đã có model Book, ta cần thêm 1 column mới dạng string (tên column bất kỳ, ko nhất thiết là tên uploader)
     rails g migration add_image_to_books image:string
     rails db:migrate
    ```


