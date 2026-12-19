# Đóng góp

Repo là đích public. Mọi skill vào đây đi qua cùng một cổng, kể cả skill của chính Noopworks.

## Skill được nhận khi

- Chỉ chứa quy trình và phán đoán dùng lại được. Dữ kiện của một tổ chức (tên hệ thống, khách hàng, người, domain, URL nội
  bộ, quy ước riêng) nằm ở cấu hình agent của tổ chức đó, không nằm trong skill.
- Đã dùng trong việc thật, có ca test phân biệt được (có skill và không có skill cho kết quả khác nhau).
- Frontmatter hợp lệ theo định dạng `SKILL.md`; skill khác mà nó cần được khai rõ.

## Cổng trước khi mở PR

1. Rà tay toàn bộ nội dung, kể cả `references/`, `scripts/`, `evals/`.
2. Quét rò bằng denylist của **mọi** tổ chức bạn làm việc. Denylist là dữ liệu nhạy cảm: chỉ để ở máy (`*.local`,
   gitignored), không đưa vào repo nào.
3. Mở PR. CI (`secret-scan`) quét lại; PR chỉ được merge khi mọi check pass và người duyệt đã đọc diff.

## Bố cục

```
skills/<tên-skill>/
├── SKILL.md
├── references/   (tuỳ chọn)
├── scripts/      (tuỳ chọn)
└── evals/        (tuỳ chọn)
```

## Commit và phiên bản

- Conventional Commits, squash merge.
- Phát hành bằng tag semver; người dùng cài theo tag đã ghim, không theo `main`.

Đóng góp được cấp phép theo [Apache-2.0](LICENSE).
