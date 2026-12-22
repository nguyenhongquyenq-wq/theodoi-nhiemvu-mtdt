[index.html](https://github.com/user-attachments/files/36705275/index.html)
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="utf-8">
<title>Theo dõi nhiệm vụ HĐQT, Ban Giám đốc</title>
<meta name="claude:search" content="Trang theo dõi nhiệm vụ do Hội đồng quản trị và Ban Giám đốc giao cho các phòng, đội của một công ty môi trường và đô thị. Có tổng quan quá hạn, đến hạn, danh sách nhiệm vụ có bộ lọc, thêm sửa nhiệm vụ và kết quả theo đơn vị. Giao diện xanh lục, tiếng Việt, giống một bảng theo dõi công việc nội bộ.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700&display=swap">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
--bg:#f3f6f4;--sf:#fff;--tx:#17231d;--mu:#5d6d64;--ln:#d9e2dc;--pr:#14603f;--pr2:#e3f1e9;--red:#b3261e;--red2:#fbe7e5;--amb:#a15c00;--amb2:#fdf0d9;--grn:#1d7a46;--grn2:#e1f3e8;--blu:#2f5d8a;--blu2:#e4edf6}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#101814;--sf:#18221d;--tx:#e8efea;--mu:#9bada1;--ln:#2b3a32;--pr:#5fc08c;--pr2:#1d3328;--red:#ff9a92;--red2:#3a1f1d;--amb:#f0b85a;--amb2:#382b14;--grn:#6fd49a;--grn2:#183324;--blu:#8fb8e3;--blu2:#1c2a3a}}
:root[data-theme="dark"]{--bg:#101814;--sf:#18221d;--tx:#e8efea;--mu:#9bada1;--ln:#2b3a32;--pr:#5fc08c;--pr2:#1d3328;--red:#ff9a92;--red2:#3a1f1d;--amb:#f0b85a;--amb2:#382b14;--grn:#6fd49a;--grn2:#183324;--blu:#8fb8e3;--blu2:#1c2a3a}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:15px/1.5 "Be Vietnam Pro",system-ui,"Segoe UI",sans-serif}
header{background:var(--pr);color:#fff;padding:18px 20px 0}
header h1{margin:0;font-size:20px;font-weight:700}
header p{margin:2px 0 12px;font-size:13px;opacity:.85}
nav{display:flex;gap:4px;overflow-x:auto}
nav button{background:none;border:0;color:#fff;opacity:.75;padding:10px 14px;font:inherit;font-weight:500;cursor:pointer;border-bottom:3px solid transparent;white-space:nowrap}
nav button.on{opacity:1;border-color:#fff}
main{max-width:1100px;margin:0 auto;padding:18px 16px 40px}
.sec{display:none}.sec.on{display:block}
h2{font-size:17px;margin:22px 0 8px}
.sub{color:var(--mu);font-size:13px;margin:0 0 12px}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px}
.st{background:var(--sf);border:1px solid var(--ln);border-left:5px solid var(--c);border-radius:6px;padding:12px 14px;text-align:left;cursor:pointer;font:inherit;color:var(--tx)}
.st b{display:block;font-size:28px;line-height:1.1;color:var(--c)}
.st span{font-size:13px;color:var(--mu)}
.box{background:var(--sf);border:1px solid var(--ln);border-radius:6px;padding:14px}
.bars{display:flex;align-items:flex-end;gap:6px;height:170px;padding-top:6px}
.bar{flex:1;display:flex;flex-direction:column;justify-content:flex-end;align-items:center;height:100%;cursor:pointer;background:none;border:0;padding:0;font:inherit;color:var(--tx)}
.bar i{display:block;width:100%;max-width:38px;background:var(--pr);border-radius:3px 3px 0 0;min-height:2px}
.bar small{font-size:11px;color:var(--mu);margin-top:4px}
.bar em{font-style:normal;font-size:12px;font-weight:600}
.tools{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:10px}
input,select,textarea{font:inherit;color:var(--tx);background:var(--sf);border:1px solid var(--ln);border-radius:6px;padding:7px 9px;min-width:0}
.tools input{flex:1 1 220px}
button.b{font:inherit;font-weight:600;border:1px solid var(--pr);background:var(--pr);color:#fff;border-radius:6px;padding:7px 14px;cursor:pointer}
button.b.o{background:none;color:var(--pr)}
button.b.d{background:var(--red);border-color:var(--red)}
button:focus-visible,input:focus-visible,select:focus-visible,textarea:focus-visible{outline:2px solid var(--pr);outline-offset:2px}
.tw{overflow-x:auto;background:var(--sf);border:1px solid var(--ln);border-radius:6px}
table{border-collapse:collapse;width:100%;min-width:760px;font-size:14px}
th,td{padding:9px 10px;text-align:left;border-bottom:1px solid var(--ln);vertical-align:top}
th{font-size:12.5px;color:var(--mu);font-weight:600;background:var(--bg)}
td.n{white-space:nowrap}
.tag{display:inline-block;padding:2px 9px;border-radius:99px;font-size:12.5px;font-weight:600;white-space:nowrap;background:var(--c2);color:var(--c)}
.over{--c:var(--red);--c2:var(--red2)}.due7{--c:var(--amb);--c2:var(--amb2)}.ontime{--c:var(--blu);--c2:var(--blu2)}.done{--c:var(--grn);--c2:var(--grn2)}
.empty{padding:26px;text-align:center;color:var(--mu)}
.dlg{position:fixed;inset:0;background:rgba(0,0,0,.45);display:none;align-items:flex-start;justify-content:center;overflow:auto;padding:20px 12px;z-index:20}
.dlg.on{display:flex}
.dlg .box{width:min(560px,100%);margin:auto}
.fg{display:grid;gap:10px;grid-template-columns:1fr 1fr}
.fg label{display:flex;flex-direction:column;gap:3px;font-size:13px;color:var(--mu)}
.fg .w{grid-column:1/-1}
.acts{display:flex;gap:8px;justify-content:flex-end;margin-top:14px;flex-wrap:wrap}
.note{font-size:13px;color:var(--mu);background:var(--sf);border:1px dashed var(--ln);border-radius:6px;padding:9px 12px;margin-bottom:14px}
@media (max-width:520px){.fg{grid-template-columns:1fr}}
</style>
</head>
<body>
<header>
<div style="display:flex;justify-content:flex-end;align-items:center;gap:10px;font-size:13px"><span id="who"></span><button class="b o" id="cp" style="display:none;color:#fff;border-color:#fff;padding:3px 10px">Đổi mật khẩu</button><button class="b o" id="lo" style="display:none;color:#fff;border-color:#fff;padding:3px 10px">Đăng xuất</button></div>
<h1>Theo dõi nhiệm vụ</h1>
<p>Công ty Cổ phần Môi trường và Phát triển đô thị Quảng Bình. Nhiệm vụ do Hội đồng quản trị, Ban Giám đốc giao</p>
<nav id="nav"></nav>
</header>
<main>
<div class="note">Dữ liệu dùng chung cho cả Công ty, mọi thay đổi được cập nhật cho những người đang mở trang.</div>
<div class="note" id="deny" style="display:none;color:var(--red);border-color:var(--red)"></div>

<section class="sec" id="s-tq">
<h2 style="margin-top:0">Tình hình thực hiện nhiệm vụ</h2>
<p class="sub">Bấm vào từng ô để mở danh sách nhiệm vụ tương ứng.</p>
<div class="stats" id="stats"></div>
<h2>Hạn hoàn thành theo tháng</h2>
<p class="sub">Số nhiệm vụ đến hạn trong từng tháng của năm nay. Bấm vào cột để mở danh sách của tháng đó.</p>
<div class="box"><div class="bars" id="bars"></div></div>
<h2>Cập nhật gần đây</h2>
<div class="tw"><table style="min-width:0"><tbody id="recent"></tbody></table></div>
</section>

<section class="sec" id="s-ds">
<h2 style="margin-top:0">Danh sách nhiệm vụ</h2>
<div class="tools">
<input id="q" type="search" placeholder="Tìm theo nội dung, mã, đơn vị">
<select id="fst"><option value="">Tất cả tình trạng</option><option value="over">Quá hạn</option><option value="due7">Đến hạn trong 7 ngày</option><option value="ontime">Trong hạn</option><option value="done">Đã hoàn thành</option></select>
<select id="fsrc"></select>
<select id="fun"></select>
<button class="b o" id="clr">Bỏ lọc</button>
</div>
<div class="tools">
<button class="b" id="add">Thêm nhiệm vụ</button>
<button class="b o" id="csv">Xuất bảng CSV</button>
</div>
<div class="tw"><table><thead><tr><th>Mã</th><th>Nhiệm vụ</th><th>Nguồn giao</th><th>Đơn vị chủ trì</th><th>Hạn hoàn thành</th><th>Tình trạng</th><th></th></tr></thead><tbody id="rows"></tbody></table></div>
</section>

<section class="sec" id="s-dv">
<h2 style="margin-top:0">Kết quả thực hiện của các phòng, đội</h2>
<p class="sub">Tỷ lệ hoàn thành tính trên tổng số nhiệm vụ đơn vị chủ trì. Xanh: hoàn thành từ 70% và quá hạn dưới 3 nhiệm vụ. Vàng: từ 50%. Đỏ: dưới 50%.</p>
<div class="tw"><table><thead><tr><th>Đơn vị</th><th>Được giao</th><th>Hoàn thành</th><th>Quá hạn</th><th>Tỷ lệ</th><th></th></tr></thead><tbody id="units"></tbody></table></div>
</section>
</main>

<div id="login" style="position:fixed;inset:0;z-index:30;background:var(--bg);display:flex;align-items:center;justify-content:center;padding:20px"><div class="box" style="max-width:420px;text-align:center"><h2 style="margin-top:0">Theo dõi nhiệm vụ</h2><p class="sub">Công ty Cổ phần Môi trường và Phát triển đô thị Quảng Bình. Đăng nhập bằng Gmail đã được cấp quyền để xem và cập nhật nhiệm vụ.</p><div style="display:grid;gap:8px;text-align:left"><input id="le1" type="email" placeholder="Gmail đăng nhập" autocomplete="username" style="width:100%"><input id="le2" type="password" placeholder="Mật khẩu" autocomplete="current-password" style="width:100%"><button class="b" id="le">Đăng nhập</button><button class="b o" id="lf" style="border:0;padding:2px">Quên mật khẩu?</button></div><div class="sub" style="margin:12px 0 8px">hoặc</div><button class="b o" id="lg">Đăng nhập bằng Google</button><div id="lgm" class="sub" style="color:var(--red);margin-top:10px"></div></div></div>
<div id="pw" style="position:fixed;inset:0;z-index:31;background:var(--bg);display:none;align-items:flex-start;justify-content:center;overflow:auto;padding:20px"><div class="box" style="max-width:420px;width:100%;margin:auto"><h2 style="margin-top:0">Đổi mật khẩu</h2><p class="sub">Tài khoản đang dùng mật khẩu mặc định. Hãy đặt mật khẩu riêng (ít nhất 8 ký tự) trước khi sử dụng.</p><div style="display:grid;gap:8px"><input id="pw0" type="password" placeholder="Mật khẩu hiện tại" autocomplete="current-password"><input id="pw1" type="password" placeholder="Mật khẩu mới" autocomplete="new-password"><input id="pw2" type="password" placeholder="Nhập lại mật khẩu mới" autocomplete="new-password"></div><div id="pwm" class="sub" style="color:var(--red);margin-top:8px"></div><div class="acts"><button class="b o" id="pwx">Hủy</button><button class="b" id="pwok">Đổi mật khẩu</button></div></div></div>
<div class="dlg" id="dlg"><div class="box" id="dbox"></div></div>

<script type="module">
import {initializeApp} from "https://www.gstatic.com/firebasejs/10.14.1/firebase-app.js";
import {getAuth,GoogleAuthProvider,signInWithPopup,signOut,onAuthStateChanged,signInWithEmailAndPassword,sendPasswordResetEmail,updatePassword,reauthenticateWithCredential,EmailAuthProvider} from "https://www.gstatic.com/firebasejs/10.14.1/firebase-auth.js";
import {getFirestore,collection,doc,setDoc,deleteDoc,getDoc,onSnapshot,writeBatch} from "https://www.gstatic.com/firebasejs/10.14.1/firebase-firestore.js";
var CFG={apiKey:"AIzaSyAOqtjZ1lIo-Phx-KHPbCG-kvfXm57-1No",authDomain:"theodoi-nhiemvu-mtdt.firebaseapp.com",projectId:"theodoi-nhiemvu-mtdt",storageBucket:"theodoi-nhiemvu-mtdt.firebasestorage.app",messagingSenderId:"1553566318",appId:"1:1553566318:web:da413f5e4c0142762ab47f"};
var fapp=initializeApp(CFG),auth=getAuth(fapp),db=getFirestore(fapp),unsub=null;
var SRC=["Hội đồng quản trị","Ban Giám đốc"];
var UNITS=["Ban Giám đốc","Phòng Hành chính - Tổng hợp","Phòng Kế hoạch - Kỹ thuật","Phòng Tài chính - Kế toán","Đội Môi trường 1","Đội Môi trường 2","Đội Xây dựng công trình và quản lý bãi rác","Đội Xe máy","Đội QLVH hệ thống Thoát nước và Xử lý nước thải","Đội QLVH Điện Chiếu sáng công cộng","Trung tâm QLVHKT Nhà lưu trú công vụ","Tổ sản xuất chế phẩm sinh học","Tổ Quản lý Khách hàng và Thu giá dịch vụ"];
var KEY="ctymtdt_nhiemvu_v3",$=function(i){return document.getElementById(i)};
function iso(n){var d=new Date();d.setDate(d.getDate()+n);return d.toISOString().slice(0,10)}
var today=iso(0);
function seed(){return [{"id": "NV-001", "nd": "Ký phụ lục hợp đồng thuê máy ủi số 19.6/2026/HĐKT-D60P với Công ty TNHH Tổng hợp Đức Chiến; từ 01/12/2026 nghiệm thu theo khối lượng hàng tháng để thanh toán", "src": "Hội đồng quản trị", "un": "Đội Xây dựng công trình và quản lý bãi rác", "due": "", "done": false, "kq": "", "upd": "2026-12-01"}, {"id": "NV-002", "nd": "Khảo sát, hoàn chỉnh hồ sơ, thủ tục mua máy ủi đã qua sử dụng phục vụ Bãi rác chung Đồng Hới - Bố Trạch (Kế hoạch 515/KH-MTĐT)", "src": "Hội đồng quản trị", "un": "Phòng Kế hoạch - Kỹ thuật", "due": "2027-01-31", "done": false, "kq": "", "upd": "2026-12-01"}, {"id": "NV-003", "nd": "Đạt doanh thu Quý IV/2026 là 21,40 tỷ đồng (cả năm 2026 là 75,90 tỷ đồng)", "src": "Hội đồng quản trị", "un": "Ban Giám đốc", "due": "2026-12-31", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-004", "nd": "Điều hành, nghiệm thu, thanh toán dịch vụ công ích tại các phường Đồng Hới, Đồng Thuận, Đồng Sơn và vận chuyển, xử lý rác Lệ Thủy (cũ)", "src": "Hội đồng quản trị", "un": "Ban Giám đốc", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-005", "nd": "Làm việc với các sở và UBND phường để phê duyệt giá, dự toán và ký hợp đồng đặt hàng các dịch vụ còn lại năm 2026", "src": "Hội đồng quản trị", "un": "Phòng Kế hoạch - Kỹ thuật", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-006", "nd": "Ký hợp đồng nghĩa trang với Sở Nội vụ, hợp đồng vận hành Nhà lưu trú công vụ đường Trương Pháp; tìm dự án mới, mở rộng địa bàn vận chuyển rác, cho thuê xe máy", "src": "Hội đồng quản trị", "un": "Ban Giám đốc", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-007", "nd": "Rà soát, đánh giá nhiệm vụ phân cấp, phân quyền trong Công ty, tránh chồng chéo", "src": "Hội đồng quản trị", "un": "Phòng Hành chính - Tổng hợp", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-008", "nd": "Xây dựng bộ công cụ đánh giá hiệu quả công việc (KPI) theo yêu cầu 6 rõ", "src": "Hội đồng quản trị", "un": "Phòng Hành chính - Tổng hợp", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-009", "nd": "Xây dựng kế hoạch thực hiện Chương trình hành động 39-CTr/TU của Ban Thường vụ Tỉnh ủy (Phó Giám đốc Lê Viết Hợp chủ trì)", "src": "Hội đồng quản trị", "un": "Ban Giám đốc", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-010", "nd": "Nghiên cứu đề xuất, giới thiệu nguồn nhân sự để kiện toàn Ban Giám đốc", "src": "Hội đồng quản trị", "un": "Ban Giám đốc", "due": "2026-10-20", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-011", "nd": "Triển khai xây dựng Trụ sở làm việc tại 18 Trần Hưng Đạo, phân tích hiệu quả kinh tế cùng tư vấn để trình UBND tỉnh xin chủ trương đầu tư (phối hợp Phòng Tài chính - Kế toán)", "src": "Hội đồng quản trị", "un": "Phòng Kế hoạch - Kỹ thuật", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-012", "nd": "Nghiên cứu phương án xử lý tài sản hình thành từ ngân sách trị giá 6,9 tỷ đồng (hoán đổi công nợ hoặc trả nợ bằng tiền)", "src": "Hội đồng quản trị", "un": "Phòng Tài chính - Kế toán", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-013", "nd": "Xây dựng phương án khai thác, vận hành Trung tâm Vì sự phát triển Phụ nữ Bắc Trung Bộ (Quyết định 2259/QĐ-UBND)", "src": "Hội đồng quản trị", "un": "Trung tâm QLVHKT Nhà lưu trú công vụ", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-014", "nd": "Xây dựng phương án chuyển đổi thời gian thu gom, vận chuyển rác thải bảo đảm mỹ quan đô thị", "src": "Hội đồng quản trị", "un": "Ban Giám đốc", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-015", "nd": "Hoàn thiện thủ tục mua 03 xe ép rác, sửa chữa xe quét đường, mua xe nâng người làm việc trên cao lớn hơn 12m", "src": "Hội đồng quản trị", "un": "Phòng Kế hoạch - Kỹ thuật", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-016", "nd": "Tuyên truyền, hướng dẫn khách hàng thanh toán giá dịch vụ thu gom rác qua tài khoản", "src": "Hội đồng quản trị", "un": "Tổ Quản lý Khách hàng và Thu giá dịch vụ", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-017", "nd": "Xây dựng phương án lắp giám sát hành trình xe ép rác, tối ưu cung đường vận chuyển", "src": "Hội đồng quản trị", "un": "Ban Giám đốc", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-018", "nd": "Nghiên cứu đầu tư điểm tập kết rác nổi có camera cảnh báo, giám sát", "src": "Hội đồng quản trị", "un": "Ban Giám đốc", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-019", "nd": "Đẩy mạnh thử nghiệm ứng dụng sinh học trong xử lý rác thải, thoát nước và xử lý nước thải", "src": "Hội đồng quản trị", "un": "Tổ sản xuất chế phẩm sinh học", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-020", "nd": "Xây dựng phương án tiết kiệm điện trong thoát nước và xử lý nước thải", "src": "Hội đồng quản trị", "un": "Đội QLVH hệ thống Thoát nước và Xử lý nước thải", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-021", "nd": "Thiết lập hệ thống thông tin, cơ sở dữ liệu thoát nước đô thị theo Thông tư 69/2026/TT-BXD", "src": "Hội đồng quản trị", "un": "Đội QLVH hệ thống Thoát nước và Xử lý nước thải", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-022", "nd": "Hoàn thành tồn tại, lập báo cáo thử nghiệm sản xuất RDF cung cấp nhà máy xi măng", "src": "Hội đồng quản trị", "un": "Ban Giám đốc", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-023", "nd": "Hoàn chỉnh thủ tục kiểm kê khí nhà kính, xây dựng kế hoạch giảm phát thải", "src": "Hội đồng quản trị", "un": "Ban Giám đốc", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-024", "nd": "Hoàn thiện hồ sơ khởi kiện Công ty VNP (Phó Giám đốc Lê Viết Hợp đại diện Công ty)", "src": "Hội đồng quản trị", "un": "Ban Giám đốc", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-025", "nd": "Thuê tư vấn định giá ki ốt tại 18 Trần Hưng Đạo để xử lý công nợ Công ty Khôi Nguyên", "src": "Hội đồng quản trị", "un": "Phòng Tài chính - Kế toán", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-026", "nd": "Chi trả cổ tức năm 2025 cho cổ đông", "src": "Hội đồng quản trị", "un": "Phòng Tài chính - Kế toán", "due": "2026-10-27", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-027", "nd": "Bảo đảm an toàn vệ sinh lao động, an toàn giao thông, PCCC - CNCH; phương án phòng chống mưa bão, ngập lụt", "src": "Hội đồng quản trị", "un": "Ban Giám đốc", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}, {"id": "NV-028", "nd": "Tăng cường kiểm tra, giám sát thực tế ở cơ sở, địa bàn sản xuất kinh doanh", "src": "Hội đồng quản trị", "un": "Ban Giám đốc", "due": "", "done": false, "kq": "", "upd": "2026-10-13"}]}
var T=[];
function clean(t){return{id:t.id,nd:t.nd,src:t.src,un:t.un,due:t.due||"",done:!!t.done,kq:t.kq||"",upd:t.upd||today}}
function saveTask(t,m){m.textContent="Đang lưu...";return setDoc(doc(db,"tasks",t.id),clean(t)).then(close).catch(function(e){m.textContent="Không lưu được: "+(e.code==="permission-denied"?"tài khoản này chưa có quyền sửa.":e.message)})}
function seedOnce(){getDoc(doc(db,"meta","seed")).then(function(m){if(m.exists())return;var b=writeBatch(db);seed().forEach(function(t){b.set(doc(db,"tasks",t.id),clean(t))});b.set(doc(db,"meta","seed"),{at:today});return b.commit()}).catch(function(){})}
var LBL={over:"Quá hạn",due7:"Đến hạn trong 7 ngày",ontime:"Trong hạn",done:"Đã hoàn thành"};
function st(t){if(t.done)return"done";var d=(new Date(t.due)-new Date(today))/864e5;return d<0?"over":d<=7?"due7":"ontime"}
function fd(s){return s?s.split("-").reverse().join("/"):"Chưa có hạn"}
function esc(s){return String(s==null?"":s).replace(/[&<>"]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}
var F={q:"",st:"",src:"",un:"",m:""};
var TABS=[["s-tq","Tổng quan"],["s-ds","Danh sách nhiệm vụ"],["s-dv","Kết quả các phòng, đội"]];
function show(id){TABS.forEach(function(t){$(t[0]).classList.toggle("on",t[0]===id)});
 var b=$("nav").children;for(var i=0;i<b.length;i++)b[i].classList.toggle("on",TABS[i][0]===id);try{location.hash=id.slice(2)}catch(e){}}
$("nav").innerHTML=TABS.map(function(t){return'<button data-t="'+t[0]+'">'+t[1]+'</button>'}).join("");
$("nav").onclick=function(e){if(e.target.dataset.t)show(e.target.dataset.t)};
function go(f){F=Object.assign({q:"",st:"",src:"",un:"",m:""},f);$("q").value=F.q;$("fst").value=F.st;$("fsrc").value=F.src;$("fun").value=F.un;show("s-ds");rows()}
function opts(el,all,arr){el.innerHTML='<option value="">'+all+'</option>'+arr.map(function(a){return'<option>'+esc(a)+'</option>'}).join("")}
opts($("fsrc"),"Tất cả nguồn giao",SRC);opts($("fun"),"Tất cả đơn vị chủ trì",UNITS);
function overview(){
 var c={over:0,due7:0,ontime:0,done:0};T.forEach(function(t){c[st(t)]++});
 var defs=[["",T.length,"Toàn bộ nhiệm vụ","var(--pr)"],["over",c.over,"Quá hạn","var(--red)"],["due7",c.due7,"Đến hạn trong 7 ngày","var(--amb)"],["ontime",c.ontime,"Trong hạn","var(--blu)"],["done",c.done,"Đã hoàn thành","var(--grn)"]];
 $("stats").innerHTML=defs.map(function(d){return'<button class="st" style="--c:'+d[3]+'" data-s="'+d[0]+'"><b>'+d[1]+'</b><span>'+d[2]+'</span></button>'}).join("");
 var y=new Date().getFullYear(),m=[];for(var i=0;i<12;i++)m.push(0);
 T.forEach(function(t){if(t.due&&+t.due.slice(0,4)===y)m[+t.due.slice(5,7)-1]++});
 var mx=Math.max.apply(null,m.concat([1]));
 $("bars").innerHTML=m.map(function(v,i){return'<button class="bar" data-m="'+(i+1)+'" title="Tháng '+(i+1)+': '+v+' nhiệm vụ"><em>'+(v||"")+'</em><i style="height:'+Math.round(v/mx*120)+'px"></i><small>T'+(i+1)+'</small></button>'}).join("");
 var r=T.slice().sort(function(a,b){return(b.upd||"")<(a.upd||"")?-1:1}).slice(0,5);
 $("recent").innerHTML=r.map(function(t){return'<tr><td class="n">'+fd(t.upd)+'</td><td>'+esc(t.id)+' '+esc(t.nd)+'</td><td><span class="tag '+st(t)+'">'+LBL[st(t)]+'</span></td></tr>'}).join("")||'<tr><td class="empty">Chưa có cập nhật.</td></tr>'}
$("stats").onclick=function(e){var b=e.target.closest("button");if(b)go({st:b.dataset.s})};
$("bars").onclick=function(e){var b=e.target.closest("button");if(b)go({m:b.dataset.m})};
function list(){var q=F.q.toLowerCase();return T.filter(function(t){
 return(!q||(t.id+" "+t.nd+" "+t.un+" "+t.src).toLowerCase().indexOf(q)>=0)&&(!F.st||st(t)===F.st)&&(!F.src||t.src===F.src)&&(!F.un||t.un===F.un)&&(!F.m||(t.due&&+t.due.slice(5,7)===+F.m&&+t.due.slice(0,4)===new Date().getFullYear()))
 }).sort(function(a,b){return(a.due||"9")<(b.due||"9")?-1:1})}
function rows(){var L=list();
 $("rows").innerHTML=L.map(function(t){var s=st(t);return'<tr><td class="n">'+esc(t.id)+'</td><td>'+esc(t.nd)+(t.kq?'<div class="sub" style="margin:2px 0 0">Kết quả: '+esc(t.kq)+'</div>':'')+'</td><td>'+esc(t.src)+'</td><td>'+esc(t.un)+'</td><td class="n">'+fd(t.due)+'</td><td><span class="tag '+s+'">'+LBL[s]+'</span></td><td><button class="b o" data-e="'+esc(t.id)+'">Sửa</button></td></tr>'}).join("")||'<tr><td colspan="7" class="empty">Không có nhiệm vụ nào khớp bộ lọc. Bấm Bỏ lọc để xem toàn bộ.</td></tr>'}
["q","fst","fsrc","fun"].forEach(function(i){$(i).oninput=function(){F.q=$("q").value;F.st=$("fst").value;F.src=$("fsrc").value;F.un=$("fun").value;rows()}});
$("clr").onclick=function(){go({})};
$("rows").onclick=function(e){if(e.target.dataset.e)edit(e.target.dataset.e)};
function units(){$("units").innerHTML=UNITS.map(function(u){var a=T.filter(function(t){return t.un===u}),d=a.filter(function(t){return t.done}).length,o=a.filter(function(t){return st(t)==="over"}).length,p=a.length?Math.round(d/a.length*100):0;
 var c=p>=70&&o<3?"done":p>=50?"due7":"over";
 return'<tr><td>'+esc(u)+'</td><td>'+a.length+'</td><td>'+d+'</td><td>'+o+'</td><td><span class="tag '+c+'">'+p+'%</span></td><td><button class="b o" data-u="'+esc(u)+'">Xem</button></td></tr>'}).join("")}
$("units").onclick=function(e){if(e.target.dataset.u)go({un:e.target.dataset.u})};
function open(h){$("dbox").innerHTML=h;$("dlg").classList.add("on")}
function close(){$("dlg").classList.remove("on")}
function sel(a,v){return a.map(function(x){return'<option'+(x===v?' selected':'')+'>'+esc(x)+'</option>'}).join("")}
function edit(id){var t=T.filter(function(x){return x.id===id})[0],n=!t;
 if(n){var k=T.length+1,m=0;T.forEach(function(x){m=Math.max(m,parseInt(x.id.slice(3),10)||0)});t={id:"NV-"+("00"+(m+1)).slice(-3),nd:"",src:SRC[0],un:UNITS[0],due:"",done:false,kq:""}}
 open('<h2 style="margin-top:0">'+(n?"Thêm nhiệm vụ":"Sửa nhiệm vụ "+esc(t.id))+'</h2><div class="fg"><label class="w">Nội dung nhiệm vụ<textarea id="f-nd" rows="3">'+esc(t.nd)+'</textarea></label><label>Nguồn giao<select id="f-src">'+sel(SRC,t.src)+'</select></label><label>Hạn hoàn thành<input id="f-due" type="date" value="'+esc(t.due)+'"></label><label class="w">Đơn vị chủ trì<select id="f-un">'+sel(UNITS,t.un)+'</select></label><label class="w">Kết quả, văn bản đã ban hành<input id="f-kq" value="'+esc(t.kq)+'"></label><label class="w" style="flex-direction:row;align-items:center;gap:8px"><input id="f-done" type="checkbox"'+(t.done?" checked":"")+'> Đã hoàn thành</label></div><div id="msg" class="sub" style="color:var(--red);margin-top:8px"></div><div class="acts">'+(n?'':'<button class="b d" id="f-del">Xóa nhiệm vụ</button>')+'<button class="b o" id="f-x">Hủy</button><button class="b" id="f-ok">Lưu</button></div>');
 $("f-x").onclick=close;
 $("f-ok").onclick=function(){var nd=$("f-nd").value.trim();if(!nd){$("msg").textContent="Nhập nội dung nhiệm vụ trước khi lưu.";return}
  t.nd=nd;t.src=$("f-src").value;t.un=$("f-un").value;t.due=$("f-due").value;t.kq=$("f-kq").value.trim();t.done=$("f-done").checked;t.upd=today;
  saveTask(t,$("msg"))};
 if(!n)$("f-del").onclick=function(){$("f-del").textContent="Xóa hẳn nhiệm vụ này?";$("f-del").onclick=function(){deleteDoc(doc(db,"tasks",id)).then(close).catch(function(e){$("msg").textContent="Không xóa được: "+(e.code==="permission-denied"?"tài khoản này chưa có quyền.":e.message)})}}}
$("add").onclick=function(){edit(null)};
$("csv").onclick=function(){var L=list(),q=function(s){return'"'+String(s==null?"":s).replace(/"/g,'""')+'"'};
 var out=["Mã,Nhiệm vụ,Nguồn giao,Đơn vị chủ trì,Hạn hoàn thành,Tình trạng,Kết quả"].concat(L.map(function(t){return[t.id,t.nd,t.src,t.un,fd(t.due),LBL[st(t)],t.kq].map(q).join(",")})).join("\n");
 open('<h2 style="margin-top:0">Bảng CSV</h2><p class="sub">Chọn toàn bộ nội dung, sao chép và dán vào Excel hoặc file .csv.</p><textarea id="csvt" rows="10" style="width:100%" readonly>'+esc(out)+'</textarea><div class="acts"><button class="b" id="csvx">Đóng</button></div>');
 $("csvt").focus();$("csvt").select();$("csvx").onclick=close};
$("dlg").onclick=function(e){if(e.target===$("dlg"))close()};
function render(){overview();rows();units()}
$("lg").onclick=function(){$("lgm").textContent="";signInWithPopup(auth,new GoogleAuthProvider()).catch(function(e){$("lgm").textContent=e.code==="auth/popup-closed-by-user"?"":"Không đăng nhập được ("+e.code+"). Hãy cho phép cửa sổ bật lên rồi thử lại."})};
function em(c){return c==="auth/invalid-credential"||c==="auth/wrong-password"||c==="auth/user-not-found"||c==="auth/invalid-email"?"Sai Gmail hoặc mật khẩu.":c==="auth/too-many-requests"?"Thử quá nhiều lần, hãy đợi vài phút rồi thử lại.":"Không đăng nhập được ("+c+")."}
function dn(){$("lgm").textContent="";signInWithEmailAndPassword(auth,$("le1").value.trim(),$("le2").value).catch(function(e){$("lgm").textContent=em(e.code)})}
$("le").onclick=dn;$("le2").onkeydown=function(e){if(e.key==="Enter")dn()};
$("lf").onclick=function(){var v=$("le1").value.trim();if(!v){$("lgm").textContent="Nhập Gmail rồi bấm Quên mật khẩu.";return}sendPasswordResetEmail(auth,v).then(function(){$("lgm").textContent="Nếu Gmail này có tài khoản, thư đặt lại mật khẩu đã được gửi (xem cả thư rác)."}).catch(function(e){$("lgm").textContent=em(e.code)})};
function showPw(f){$("pwx").style.display=f?"none":"";$("pw0").value=$("pw1").value=$("pw2").value="";$("pwm").textContent="";$("pw").style.display="flex"}
$("cp").onclick=function(){showPw(false)};
$("pwx").onclick=function(){$("pw").style.display="none"};
$("pwok").onclick=function(){var u=auth.currentUser,a=$("pw1").value,m=$("pwm");if(!u)return;
 if(a.length<8){m.textContent="Mật khẩu mới cần ít nhất 8 ký tự.";return}
 if(a!==$("pw2").value){m.textContent="Hai lần nhập mật khẩu mới chưa giống nhau.";return}
 if(a===$("pw0").value){m.textContent="Mật khẩu mới phải khác mật khẩu hiện tại.";return}
 m.textContent="Đang đổi...";
 reauthenticateWithCredential(u,EmailAuthProvider.credential(u.email,$("pw0").value)).then(function(){return updatePassword(u,a)}).then(function(){return setDoc(doc(db,"meta","pw_"+u.uid),{at:today})}).then(function(){$("pw").style.display="none"}).catch(function(e){m.textContent=e.code==="auth/invalid-credential"||e.code==="auth/wrong-password"?"Mật khẩu hiện tại chưa đúng.":"Không đổi được ("+e.code+")."})};
$("lo").onclick=function(){signOut(auth)};
onAuthStateChanged(auth,function(u){
 if(unsub){unsub();unsub=null}
 T=[];$("deny").style.display="none";$("pw").style.display="none";
 var pwu=!!u&&u.providerData.some(function(p){return p.providerId==="password"});$("cp").style.display=pwu?"":"none";
 if(pwu)getDoc(doc(db,"meta","pw_"+u.uid)).then(function(d){if(!d.exists())showPw(true)}).catch(function(){});
 $("login").style.display=u?"none":"flex";$("who").textContent=u?u.email:"";$("lo").style.display=u?"":"none";
 if(u){unsub=onSnapshot(collection(db,"tasks"),function(s){
  T=s.docs.map(function(d){return d.data()});render();
  if(s.empty&&!s.metadata.fromCache)seedOnce()
 },function(e){T=[];render();var d=$("deny");d.style.display="block";d.textContent=e.code==="permission-denied"?"Tài khoản "+u.email+" chưa được cấp quyền xem nhiệm vụ. Hãy đăng xuất và dùng đúng Gmail đã đăng ký, hoặc liên hệ người quản trị.":"Không tải được dữ liệu: "+e.message})}
 render()});
render();
var h=(location.hash||"").slice(1);show(["tq","ds","dv"].indexOf(h)>=0?"s-"+h:"s-tq");
window.addEventListener("hashchange",function(){var h=location.hash.slice(1);if(["tq","ds","dv"].indexOf(h)>=0)show("s-"+h)});
</script>
</body>
</html>
