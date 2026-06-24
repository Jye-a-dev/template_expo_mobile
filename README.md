Markdown
# Expo Mobile Template

## Clone repo này

```bash
git clone [https://github.com/Jye-a-dev/template_expo_mobile](https://github.com/Jye-a-dev/template_expo_mobile)
```
Template khởi tạo cho ứng dụng di động đa nền tảng (iOS/Android) bằng Expo, định hướng cấu trúc thư mục rõ ràng theo tính năng (Feature-based), sử dụng:

Expo SDK (phiên bản mới nhất)

React Native & TypeScript

Expo Router (File-based routing)

Tailwind CSS / NativeWind cho styling nhanh

Zustand cho global state management

Axios / React Query (TanStack Query) để gọi API hiệu quả

Cấu trúc module theo features (components/hooks/services/stores/types)

Placeholder cho common, config, auth, products và users

File .md song ngữ trong từng folder chính để giải thích vai trò thư mục

Template này phù hợp khi bạn muốn bắt đầu nhanh với một dự án Expo Mobile rõ cấu trúc, dễ quản lý state, dễ copy module và dễ mở rộng khi ứng dụng lớn hơn.

1. Project này đang setup theo kiểu nào?
Repo hiện tại là kiểu:

TypeScript + Expo SDK + Expo Router + NativeWind + Zustand + React Query

Đây là setup phù hợp cho:

Ứng dụng di động đa nền tảng (iOS & Android)

Client kết nối với các hệ thống REST API backend

Dự án cần cấu trúc module/feature rõ ràng

Dự án đòi hỏi quản lý state gọn nhẹ bằng Zustand

Dự án cần cache dữ liệu và handle API mượt mà với React Query

Team muốn tối ưu giao diện nhanh bằng utility-first CSS (NativeWind)

Dự án có khả năng mở rộng thêm thông báo (Push Notifications), Deep Linking, Auth Flow và đa ngôn ngữ (i18n)

Hiện tại repo có module users và auth làm ví dụ thật, giúp handle luồng đăng nhập và hiển thị thông tin cơ bản.

2. Khi nào nên dùng từng kiểu setup Mobile?
Expo (Managed Workflow)
Đây là kiểu setup của repo này.

Dùng khi:

Muốn phát triển ứng dụng iOS/Android nhanh nhất có thể

Không muốn quản lý sâu các thư mục native ios/ và android/ thủ công

Cần hệ sinh thái thư viện phong phú, được kiểm định sẵn của Expo

Tận dụng tính năng Expo Go để test nhanh trên thiết bị thật mà không cần máy Mac (đối với iOS)

Muốn tự động hóa quy trình build và deploy qua EAS (Expo Application Services)

React Native CLI (Bare Workflow)
Dùng khi:

Dự án bắt buộc phải viết hoặc can thiệp sâu vào code native C++/Java/Objective-C

Cần tích hợp các SDK native rất đặc thù chưa được Expo hỗ trợ

Team có kinh nghiệm dày dặn về mobile native và muốn kiểm soát 100% cấu trúc build

Zustand
Dùng khi:

Muốn quản lý global state (auth token, theme, user info) cực kỳ nhẹ và ít boilerplate

Không muốn setup rườm rà như Redux Toolkit

Cần giải pháp thay thế Context API để tránh việc re-render không cần thiết

Redux Toolkit
Dùng khi:

Dự án có quy mô cực kỳ lớn với luồng dữ liệu chằng chịt

Team đã quá quen thuộc với Redux và các công cụ debugging của nó

3. Cài và chạy project
Yêu cầu
Node.js (LTS phiên bản mới nhất)

Bun, Yarn hoặc NPM (Khuyến khích dùng Bun hoặc Yarn)

Expo Go app cài sẵn trên điện thoại hoặc giả lập (Android Studio / Xcode)

Kiểm tra Node.js:

```Bash
node --version
```
Cài đặt dependency
```Bash
bun install
# hoặc yarn install / npm install
```
Chạy môi trường dev
Khởi động Expo Server:

```Bash
bun start
# hoặc yarn start / npx expo start
```
Sau khi chạy lệnh trên, bạn có thể:

Quét mã QR bằng Expo Go (Android) hoặc ứng dụng Camera (iOS) để chạy trên điện thoại thật.

Nhấn a để mở giả lập Android.

Nhấn i để mở giả lập iOS.

Nhấn r để reload ứng dụng.

Build ứng dụng (EAS Build)
Cài đặt EAS CLI nếu chưa có:

```Bash
npm install -g eas-cli
```
Đăng nhập vào tài khoản Expo:

```Bash
eas login
```
Build thử nghiệm (Development/Preview):

```Bash
eas build --profile preview --platform all
```
4. Cấu trúc thư mục hiện tại
```Plaintext
app_mobile/
├─ app/                     # Expo Router (File-based Routing)
│  ├─ (auth)/               # Nhóm màn hình Login/Register
│  │  ├─ login.tsx
│  │  └─ register.tsx
│  ├─ (tabs)/               # Nhóm màn hình Tab Navigation (Main App)
│  │  ├─ _layout.tsx
│  │  ├─ index.tsx          # Trang chủ / Dashboard
│  │  └─ profile.tsx        # Trang cá nhân
│  ├─ _layout.tsx           # Root Layout (Provider setup)
│  └─ +not-found.tsx       # Màn hình 404 khi sai link
├─ src/                     # Source code chính tổ chức theo Feature
│  ├─ common/               # UI Components dùng chung (Button, Input, Card...)
│  │  ├─ components/
│  │  └─ common.md
│  ├─ config/               # Cấu hình hệ thống (API Client, Environment variables)
│  │  ├─ api.ts
│  │  └─ config.md
│  ├─ constants/            # Hằng số (Colors, Fonts, Storage Keys)
│  │  └─ Colors.ts
│  ├─ features/             # Nơi đặt các module nghiệp vụ chính
│  │  ├─ features.md
│  │  ├─ auth/              # Module xác thực
│  │  │  ├─ hooks/          # Custom hooks xử lý logic hoặc API (useLogin)
│  │  │  ├─ services/       # Hàm gọi API endpoint cho auth
│  │  │  ├─ stores/         # Zustand store lưu trạng thái đăng nhập
│  │  │  └─ types/          # TypeScript interfaces cho auth
│  │  ├─ products/          # Module sản phẩm (Placeholder)
│  │  │  ├─ components/
│  │  │  ├─ hooks/
│  │  │  └─ services/
│  │  └─ users/             # Module người dùng
│  │     ├─ hooks/
│  │     ├─ services/
│  │     └─ types/
│  └─ utils/                # Hàm tiện ích (format date, validate chuỗi...)
│     └─ helpers.ts
├─ app.json                 # File cấu hình chính của Expo App
├─ package.json
├─ tailwind.config.js       # Cấu hình NativeWind / Tailwind
└─ README.md
```
Ý nghĩa chính:

app/: Quản lý routing của ứng dụng, thư mục đổi tên theo URL mong muốn.

src/features/: Gom toàn bộ logic của một tính năng vào một nơi, tránh việc nhảy qua nhảy lại giữa các folder root xa nhau khi làm một tính năng.

hooks/: Nơi sử dụng React Query (useQuery, useMutation) để liên kết giữa services (API) và UI component.

stores/: Nơi lưu trữ global state bằng Zustand (ví dụ: useAuthStore).

5. Luồng chạy hiện tại của app
Luồng cơ bản của một tính năng (Ví dụ: Hiển thị Profile):

Người dùng mở ứng dụng, app/_layout.tsx khởi chạy và bọc các Context Provider (React Query, Theme).

Người dùng truy cập vào màn hình app/(tabs)/profile.tsx.

Màn hình Profile gọi custom hook useGetUserProfile() từ src/features/users/hooks/.

Custom hook này sử dụng useQuery của React Query, kích hoạt hàm trong services/userService.ts.

userService sử dụng instance axios từ src/config/api.ts để gửi request lên Backend.

Khi có dữ liệu trả về, dữ liệu được cache lại bởi React Query và cập nhật lên giao diện. Nếu là dữ liệu chung toàn app (như Token), nó sẽ được đẩy vào Zustand store.

Tóm tắt:

Plaintext
App Registry (_layout)
-> Screen (app/tabs)
-> Custom Hook (React Query)
-> Service (Axios Fetch)
-> Backend API
-> Zustand Store (Nếu cần lưu global)
-> UI Component re-render
6. Cách tạo một module mới theo style của repo này
Mỗi khi có tính năng lớn mới, hãy tạo một thư mục con trong src/features/. Ví dụ tạo module orders:

Plaintext
src/features/orders/
├─ components/
│  └─ OrderCard.tsx
├─ hooks/
│  ├─ useGetOrders.ts
│  └─ useCreateOrder.ts
├─ services/
│  └─ orderService.ts
├─ stores/
│  └─ useOrderStore.ts
└─ types/
   └─ order.type.ts
Sau đó tại thư mục app/, tạo file tương ứng để map giao diện:

app/orders/index.tsx (Màn hình danh sách đơn hàng)

app/orders/[id].tsx (Màn hình chi tiết đơn hàng chi tiết)

7. Quy tắc đặt tên đang dùng
Thư mục và File Component
Sử dụng PascalCase cho file component và camelCase cho thư mục feature/hook/service:

Plaintext
src/common/components/ButtonPrimary.tsx
src/features/products/hooks/useGetProducts.ts
src/features/products/services/productService.ts
Hooks và Store
Các custom hook và store bắt đầu bằng chữ use:

```Plaintext
useAuthStore.ts
useGetProducts.ts
Định dạng Types/Interfaces
Đặt tên file có hậu tố .type.ts hoặc .interface.ts:
```

```Plaintext
user.type.ts
product.interface.ts
```
8. Quản lý State và Gọi API trong repo này
Zustand Store mẫu
```TypeScript
import { create } from 'zustand';

interface AuthState {
  token: string | null;
  setToken: (token: string | null) => void;
}

export const useAuthStore = create<AuthState>((set) => ({
  token: null,
  setToken: (token) => set({ token }),
}));
React Query Hook mẫu
TypeScript
import { useQuery } from '@tanstack/react-query';
import { productService } from '../services/productService';

export const useGetProducts = () => {
  return useQuery({
    queryKey: ['products'],
    queryFn: productService.getAllProducts,
  });
};
```
9. Checklist khi tạo tính năng mới
Tạo folder feature mới trong src/features/

Định nghĩa các kiểu dữ liệu (Types) trong types/

Viết các hàm gọi API trong services/

Bọc logic API bằng React Query trong hooks/

Thiết kế giao diện nhỏ trong components/ của feature (nếu component đó không dùng chung toàn app)

Tạo file màn hình trong app/ để cấu hình router và import tính năng vào hiển thị

Kiểm tra hiển thị trên cả giả lập Android lẫn iOS (hoặc Expo Go)

10. Tóm tắt
Nếu bạn muốn một setup frontend mobile cân bằng giữa:

Tốc độ phát triển cực nhanh (Expo + NativeWind)

Quản lý routing mượt mà, trực quan (Expo Router)

Cấu trúc thư mục khoa học, không bị rối mắt khi dự án scale lớn (Feature-based architecture)

Handle dữ liệu bất đồng bộ chuyên nghiệp (React Query)
