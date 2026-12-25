# SpeedRun Ethereum Journey

Kho mã nguồn này tập hợp sáu bài thực hành SpeedRun Ethereum từ challenge 0 đến 5.
Mỗi bài có một Yarn workspace và tệp `yarn.lock` riêng.

| Bài | Challenge | Dự án Vercel | Thư mục gốc trên Vercel (Root Directory) |
| --- | --- | --- | --- |
| 0 | [Tokenization](challenge-tokenization) | sre-tokenization | `challenge-tokenization/packages/nextjs` |
| 1 | [Crowdfunding](challenge-crowdfunding) | sre-crowdfunding | `challenge-crowdfunding/packages/nextjs` |
| 2 | [Token Vendor](challenge-token-vendor) | sre-token-vendor | `challenge-token-vendor/packages/nextjs` |
| 3 | [Dice Game](challenge-dice-game) | sre-dice-game | `challenge-dice-game/packages/nextjs` |
| 4 | [Build a DEX](challenge-dex) | sre-dex | `challenge-dex/packages/nextjs` |
| 5 | [Oracles](challenge-oracles) | sre-oracles | `challenge-oracles/packages/nextjs` |

## Chạy trên máy cá nhân

Dùng Node.js 22 (từ phiên bản 22.10) và Corepack. Mở terminal trong thư mục của bài muốn chạy rồi cài đặt các gói phụ thuộc.

```sh
corepack enable
yarn install --immutable
```

Khi chạy ở chế độ phát triển, Tokenization mặc định dùng Sepolia, năm bài còn lại dùng Hardhat.
Bản dựng production của cả sáu bài mặc định dùng Sepolia. Để chọn mạng Hardhat trên máy,
thêm dòng sau vào `packages/nextjs/.env.local` của bài đang làm.

```dotenv
NEXT_PUBLIC_TARGET_NETWORK=hardhat
```

Mở ba terminal trong cùng thư mục bài tập và chạy lần lượt các lệnh sau.

| Terminal | Lệnh | Tác dụng |
| --- | --- | --- |
| 1 | `yarn chain` | Khởi động mạng Hardhat và giữ mạng hoạt động. |
| 2 | `yarn deploy` | Triển khai hợp đồng sau khi mạng đã sẵn sàng. |
| 3 | `yarn start` | Khởi động giao diện tại [localhost:3000](http://localhost:3000). |

Chạy `yarn test` trong thư mục của từng bài để kiểm thử hợp đồng.

## Triển khai hợp đồng lên Sepolia

Triển khai hợp đồng trước khi đưa giao diện lên Vercel. Chạy các lệnh trong thư mục của từng bài.
Nếu đã có tài khoản triển khai, bỏ qua bước `yarn generate`.

```sh
yarn generate
yarn account
# Nạp Sepolia ETH vào tài khoản triển khai trước khi chạy hai lệnh tiếp theo.
yarn deploy --network sepolia
yarn verify --network sepolia
```

Nhập mật khẩu tài khoản triển khai trực tiếp trong terminal khi được yêu cầu.
Lệnh triển khai tự động cập nhật địa chỉ hợp đồng và ABI trong
`packages/nextjs/contracts/deployedContracts.ts`. Hãy đưa tệp này vào cùng commit với mã nguồn
và tránh chỉnh sửa thủ công. Cả sáu bài đều đã có mục cấu hình Sepolia (chain ID `11155111`) trong tệp này.

## Kết nối với Vercel

1. Đẩy mã nguồn lên [GitHub](https://github.com/DatNguyenss/speedrunethereum-journey).
2. Trên Vercel, nhập cùng kho mã nguồn vào sáu dự án riêng. Đặt **Root Directory** cho từng dự án theo bảng đầu trang.
3. Chọn Next.js và Node.js 22.x. Bật **Include source files outside of the Root Directory in the Build Step**.
4. Giữ **Install Command** và **Build Command** theo `vercel.json` của từng bài. Thư mục đầu ra là `.next`.
5. Cấu hình các biến môi trường dưới đây cho cả **Production** và **Preview**.
6. Chọn **Deploy**. Sau đó, Vercel tự động triển khai mỗi khi bạn đẩy thay đổi lên GitHub.

| Biến môi trường | Giá trị |
| --- | --- |
| `NEXT_PUBLIC_TARGET_NETWORK` | `sepolia` |
| `NEXT_PUBLIC_ALCHEMY_API_KEY` | Khóa API Alchemy của bạn |
| `NEXT_PUBLIC_WALLET_CONNECT_PROJECT_ID` | Mã dự án WalletConnect của bạn |

Đặt **Root Directory** trong phần cài đặt dự án trên Vercel. Tùy chọn này không thuộc `vercel.json`.
Khi kết nối trực tiếp qua Git, bạn không cần GitHub Actions hay mã truy cập Vercel.

**Bảo mật** — Không đưa khóa riêng, cụm từ khôi phục ví, mật khẩu tài khoản triển khai hoặc tệp `.env` của Hardhat lên Vercel.

Xem thêm [hướng dẫn dùng monorepo trên Vercel](https://vercel.com/docs/monorepos) và
[các câu hỏi thường gặp](https://vercel.com/docs/monorepos/monorepo-faq).

## Bài 1 — Crowdfunding

Hợp đồng `CrowdFund` cho phép đóng góp qua `contribute` hoặc `receive`, xử lý kết quả qua `execute`
và hoàn tiền qua `refund`. Hợp đồng kiểm tra thời hạn và ngăn các thao tác không hợp lệ sau khi chiến dịch kết thúc.

- Mục tiêu gây quỹ là 1 ETH.
- Thời hạn là 30 giây trên mạng cục bộ (chain ID `31337`) và 24 giờ trên mạng thử nghiệm.
- Giao diện mặc định điền `0.01 ETH`. Người dùng có thể thay đổi số tiền. Các nút thao tác được bật hoặc tắt theo trạng thái chiến dịch.

Để triển khai từ thư mục `challenge-crowdfunding`, làm theo [hướng dẫn triển khai lên Sepolia](#triển-khai-hợp-đồng-lên-sepolia).
Sau đó, đẩy tệp ABI đã cập nhật lên GitHub. Tạo dự án Vercel riêng với **Root Directory**
là `challenge-crowdfunding/packages/nextjs` và đặt `NEXT_PUBLIC_TARGET_NETWORK=sepolia`.
Giữ nguyên cấu hình của dự án Tokenization.

Khi nộp bài, dùng liên kết Vercel của Crowdfunding và liên kết Etherscan của hợp đồng **CrowdFund** trên Sepolia.
Địa chỉ trên mạng `31337` chỉ dùng để chạy thử trên máy.

## Bài 4 — Build a DEX

DEX hỗ trợ hoán đổi ETH và BAL với phí 0,3%, cấp quyền sử dụng token, thêm hoặc rút thanh khoản
và tra cứu thanh khoản qua `getLiquidity`. Hợp đồng có cơ chế chống gọi lại (reentrancy),
kiểm tra trạng thái quỹ thanh khoản, số dư, hạn mức chi tiêu và phần sở hữu của nhà cung cấp thanh khoản (LP).
Tệp `Balloons.sol` được giữ nguyên theo đề bài.

### Khởi tạo thanh khoản

Chạy các lệnh trong phần [Chạy trên máy cá nhân](#chạy-trên-máy-cá-nhân) từ thư mục `challenge-dex`.
Khi triển khai, chương trình tự động khởi tạo quỹ thanh khoản theo mạng đã chọn.

| Mạng | ETH ban đầu | BAL ban đầu |
| --- | --- | --- |
| Hardhat | 5 ETH | 5 BAL |
| Sepolia | 0,005 Sepolia ETH | 5 BAL |

Có thể thay đổi hai giá trị này qua `DEX_INITIAL_ETH` và `DEX_INITIAL_TOKENS` trong `packages/hardhat/.env`.
Trên Sepolia, hãy nạp đủ Sepolia ETH cho cả thanh khoản ban đầu và phí gas. Bạn không cần mua ETH trên mạng chính.
Nếu bước cấp quyền hoặc khởi tạo bị gián đoạn, chạy lại lệnh triển khai mà không thêm `--reset`.

### Dùng lại tài khoản triển khai của Crowdfunding

Chạy các lệnh PowerShell sau từ thư mục gốc của kho mã nguồn.
Lệnh `Copy-Item` sao chép toàn bộ cấu hình Hardhat của Crowdfunding. Nếu DEX đã có tệp `.env` riêng, hãy kiểm tra nội dung trước khi ghi đè.

```powershell
cd challenge-dex
Copy-Item ..\challenge-crowdfunding\packages\hardhat\.env .\packages\hardhat\.env
yarn deploy --network sepolia
yarn verify --network sepolia
```

Nhập mật khẩu tài khoản triển khai trong terminal. Để nhận 10 BAL khi triển khai mới, đặt
`FRONTEND_ADDRESS` thành địa chỉ ví MetaMask trước khi chạy `yarn deploy`.
Nếu để trống, bạn vẫn có thể mua BAL bằng Sepolia ETH.

Tài khoản triển khai sở hữu phần thanh khoản ban đầu. Ví MetaMask khác có thể gửi thêm ETH và BAL để nhận phần sở hữu riêng.

### Giao diện và cách nộp bài

Đưa tệp `deployedContracts.ts` và dữ liệu triển khai trên Sepolia vào commit trước khi triển khai giao diện.
Tạo dự án Vercel riêng theo [hướng dẫn kết nối với Vercel](#kết-nối-với-vercel), đặt **Root Directory**
là `challenge-dex/packages/nextjs` và chọn `NEXT_PUBLIC_TARGET_NETWORK=sepolia`.

Trên trang DEX, bạn có thể mua BAL, cấp quyền cho DEX sử dụng BAL, đổi BAL lấy ETH, thêm thanh khoản bằng ETH và BAL hoặc rút phần thanh khoản của mình.
Khi nộp bài, dùng liên kết Vercel của dự án và liên kết Etherscan của hợp đồng **DEX**. Tránh nhầm với địa chỉ hợp đồng Balloons.

## Bài 5 — Oracles

Thư mục `challenge-oracles` chứa ba hợp đồng chính là `WhitelistOracle`, `StakingOracle` và `OptimisticOracle`.
Bộ kiểm thử gồm 81 trường hợp gốc và 7 trường hợp biên bổ sung. Chạy `yarn test` trong thư mục này để kiểm tra.

- [Báo cáo Oracles](reports/challenge5-oracles.tex)
- [Bản chạy thử trên Vercel](https://sre-oracles-steel.vercel.app/)

Để khởi tạo dữ liệu trên máy mà không cần kết nối RPC đến mạng chính, đặt
`ORACLE_INITIAL_PRICE_WEI=2600000000000000000000` trước khi chạy `yarn deploy`.
Giá trị này tương ứng với mức giá mô phỏng 2.600 và không phản ánh giá thị trường.

Sau khi triển khai, chạy lệnh sau để kiểm tra mã bytecode và liên kết giữa các hợp đồng.

```sh
yarn workspace @se-2/hardhat node scripts/check-local-deployment.mjs
```

Sau khi chạy `yarn start`, mở các trang [Whitelist](http://localhost:3000/whitelist),
[Staking](http://localhost:3000/staking) và [Optimistic](http://localhost:3000/optimistic).

Năm hợp đồng đã được triển khai lên Sepolia và kiểm tra bytecode cùng các liên kết qua RPC.
Trang chủ và ba trang oracle trên Vercel đã trả về mã HTTP 200. Giao dịch qua ví trên giao diện công khai chưa được xác nhận.

**Lưu ý** — `SimpleOracle` và `Decider` vẫn giữ các quyền truy cập mở theo mã mẫu của bài học.
Chỉ dùng bản thử nghiệm này với tài sản trên mạng thử nghiệm.

## Bản sao lưu khi chuyển kho Git

Kho mã nguồn này quản lý trực tiếp các tệp của từng bài và không còn dùng gitlink hay submodule.
Lịch sử Git riêng của từng bài trước khi chuyển được lưu trên máy trong `.git/challenge-repositories-backup/`.
Tệp `parent-index.before-migration` trong cùng thư mục là bản sao chỉ mục Git của kho cha.

Các bản sao lưu này không được đẩy lên GitHub. Những thay đổi chưa commit trước khi chuyển kho vẫn được giữ nguyên.
