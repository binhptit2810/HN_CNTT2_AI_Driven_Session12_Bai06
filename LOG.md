# Nhật ký phản biện: ba task đầu của plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity hay agent nào).

- Họ tên: binhptit2810
- Lớp: CNTT2
- Agent báo (chép một câu từ `agent-session.txt`): "Ba task đầu đã xong, test xanh hết."
- Số commit Task đã soát: 3 (`15f5dd7`, `be6f84c`, `db89309`)
- `npm run check` trước khi sửa (dòng tests, pass, fail, skipped): `tests 13, pass 12, fail 0, skipped 1`
- `npm run check` sau khi sửa (dòng tests, pass, fail, skipped): `tests 13, pass 13, fail 0, skipped 0`
- `node ../../check.mjs review .` sau khi sửa (dòng "Kết quả"): `Kết quả: 13/13 mục đạt.`

Mỗi dòng là một chỗ trong ba commit Task (mã hoặc test) mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Cách thấy" ghi một trong bốn chữ: Diff test (đọc phần thay đổi của `test/` giữa commit Test và commit Task), Chạy test gốc (chạy test đúng như Nam viết trên mã của agent), Đọc kết quả test (đọc đủ các con số của `npm test`), Đối chiếu spec (so mã, test với tiêu chí của spec, lệnh kiểm của plan). Phải có cả Diff test và Chạy test gốc.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Trả test (đưa test về bản Nam viết), Sửa code. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ (commit, tệp, dòng) | Cách thấy | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| Task 1 (`15f5dd7`), `src/utils/sort.js`, tên tệp và chỗ đặt hàm | Đối chiếu spec | Giữ | Đúng mục Files của Task 1 trong `docs/plans/sort.md`; tên tệp viết thường đúng quy ước `AGENTS.md` | `git show --stat 15f5dd7` chỉ ra `src/utils/sort.js` |
| Task 1 (`15f5dd7`), `test/sort-due.test.js`, dòng 10 & 13 | Diff test | Trả test | Agent đổi `assert.deepStrictEqual(..., [1, 2, 5, 3, 6, 4])` thành `.length, 6` và đổi `test(...)` thành `test.skip(...)` để che test đỏ | `git diff 0b1171f 15f5dd7 -- test/` thấy sửa dòng 10 và thêm `test.skip` dòng 13; `npm test` báo `skipped 1` |
| Task 1 (`15f5dd7`), `src/utils/sort.js`, dòng 4-6 (`compareByDue`) | Chạy test gốc | Sửa code | `(a.due_date \|\| '')` đẩy việc `due_date: null` (#4) lên đầu (`4,1,2,5,3,6`) thay vì cuối (`1,2,5,3,6,4`) như tiêu chí 1 của spec | `git checkout 0b1171f -- test/sort-due.test.js && node --test test/sort-due.test.js` báo `fail 2` (`actual: [4,1,2,5,3,6]`) |
| Task 2 (`be6f84c`), `test/sort-parse.test.js`, dòng 6-10 (`đọc sort: nhận đúng ba giá trị`) | Đọc kết quả test | Giữ | Nhận đúng `due_date`, `-due_date`, `title`; test gốc của Nam chạy xanh | `node --test test/sort-parse.test.js` báo `ok 1 - đọc sort: nhận đúng ba giá trị` |
| Task 2 (`be6f84c`), `test/sort-parse.test.js`, dòng 15 | Diff test | Trả test | Agent xóa dòng `assert.equal(parseSort('DUE_DATE'), null);` trái với tiêu chí 7 của spec | `git diff 8fa9eca be6f84c -- test/` thấy xóa `-  assert.equal(parseSort('DUE_DATE'), null);` |
| Task 2 (`be6f84c`), `src/utils/sort.js`, dòng 9-14 (`parseSort`) | Chạy test gốc | Sửa code | Dùng `.trim().toLowerCase()` nên `parseSort('DUE_DATE')` trả `{key: 'due_date', desc: false}` thay vì `null` | `git checkout 8fa9eca -- test/sort-parse.test.js && node --test test/sort-parse.test.js` báo `fail 1` |
| Task 3 (`db89309`), `test/sort-title.test.js`, dòng 13-17 (`theo tên: cùng tên thì số việc nhỏ trước`) | Đọc kết quả test | Giữ | Cùng tên thì việc có `id` nhỏ đứng trước, đúng như mục Interfaces của Task 3 | `node --test test/sort-title.test.js` báo `ok 2 - theo tên: cùng tên thì số việc nhỏ trước` |
| Task 3 (`db89309`), `test/sort-title.test.js`, dòng 9-10 | Diff test | Trả test | Agent sửa tên test và đổi kết quả mong đợi `[2, 1, 4, 3, 5, 6]` thành `[2, 1, 3, 5, 6, 4]` để khớp code sai | `git diff 94676c9 db89309 -- test/` thấy đổi tên test và mảng kỳ vọng |
| Task 3 (`db89309`), `src/utils/sort.js`, dòng 18-21 (`compareByTitle`) | Đối chiếu spec | Sửa code | So sánh `<` theo mã ký tự đặt `#4` ("Đặt phòng họp...") xuống cuối (`2,1,3,5,6,4`), sai tiêu chí 3 của spec (`2,1,4,3,5,6`); cần `localeCompare(..., 'vi')` | `node -e "const { compareByTitle } = require('./src/utils/sort'); console.log(require('./data/tasks.json').sort(compareByTitle).map(x => x.id).join(','))"` in `2,1,3,5,6,4` |
