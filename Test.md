# Deployment instruction

Demo: <https://cinema-interview.web.app/>

## Thiết lập ứng dụng

Vào thư mục ứng dụng, sau đó tạo file và setting cho .env như bên dưới

```Note
REACT_APP_CLIENT_MOVIE_ID=
REACT_APP_FIREBASE_API_KEY=
REACT_APP_FIREBASE_AUTH_DOMAIN=
REACT_APP_FIREBASE_PROJECT_ID=
REACT_APP_FIREBASE_STORAGE_BUCKET=
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=
REACT_APP_FIREBASE_APP_ID=
REACT_APP_FIREBASE_MEASUREMENT_ID=
```

Sau đó ta sử dụng lệnh tại thư mục ứng dụng để build code của ứng dụng.

```sh
npm build
```

## Cài đặt Firebase CLI

Bạn có thể cài đặt Firebase CLI cho Windows bằng sử dụng `npm` (Trình quản lý gói nút) để cài đặt CLI và kích hoạt lệnh firebase khả dụng trên toàn cầu.

1. Cài đặt [Node.js](https://nodejs.org/en/) bằng [nvm](https://github.com/nvm-sh/nvm/blob/master/README.md). Cài đặt Node.js tự động cài đặt các công cụ lệnh `npm`.

2. Cài đặt Firebase CLI qua `npm` bằng cách chạy lệnh sau:

```sh
npm install -g firebase-tools
```

## Đăng nhập và kiểm tra Firebase CLI

Sau khi cài đặt CLI, bạn phải xác thực. Sau đó, bạn có thể đăng nhập vào Firebase bằng tài khoản Google của bạn bằng cách chạy lệnh sau:

```sh
firebase login
```

## Khởi tạo dự án Firebase

Để khởi tạo một dự án Firebase mới, hãy chạy lệnh sau từ trong thư mục ứng dụng của bạn:

```sh
firebase init
````

Lệnh firebase init sẽ hướng dẫn bạn cách thiết lập thư mục dự án và một số sản phẩm Firebase. Trong quá trình khởi tạo dự án, Firebase CLI yêu cầu bạn hoàn thành các tác vụ sau:

- Chọn **Hosting: Configure files for Firebase Hosting and (optionally) set up GitHub Action deploys**
- Chọn **Create a new project** hoặc **Use an existing project**
- **What do you want to use as your public directory?** build
- **Configure as a single-page app (rewrite all urls to /index.html)?** Yes
- **Set up automatic builds and deploys with GitHub?** No

>**Note:**
>
>What do you want to use as your public directory?: ở đây yêu cầu chọn folder để render trang web . Với mặc định sẽ là thư mục tên là public nhưng chúng ta đã chạy npm build và tạo ra được thư mục build nên chọn file build.
>
>Configure as a single-page app (rewrite all urls to /index.html)?: có cấu hình ứng dụng như một single-page app không ? chúng ta sẽ chọn YES như vậy web sẽ chạy vào index.html . Nếu chọn NO họ sẽ tự tạo ra 1 file build và bên trong chứa file 404.html và index.html.
>
>Set up automatic builds and deploys with GitHub?: Bạn có thể tích hợp triển khai vào Lưu trữ Firebase thông qua Hành động GitHub.
firebase.json

Sau đó firebase sẽ tạo cho chúng ta 2 file là .firebaserc và

## Triển khai dự án Firebase

Để triển khai một dự án Firebase, hãy chạy lệnh sau từ thư mục dự án của bạn:

```sh
firebase deploy
```

Sau đó chúng ta sẽ được trả lại Hosting URL. Deploy thành công.
