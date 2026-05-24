<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bài Tập Lớn - Ma Trận Kỹ Năng CNTT</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        body { background-color: #f8f9fa; }
        .navbar-brand { font-weight: bold; }
        .section-title { border-left: 5px solid #0d6efd; padding-left: 10px; margin-bottom: 20px; }
    </style>
</head>
<body>

    <nav class="navbar navbar-expand-lg navbar-dark bg-dark sticky-top">
        <div class="container">
            <a class="navbar-brand" href="#">IT Portfolio</a>
            <div class="navbar-nav ms-auto">
                <a class="nav-link" href="#trang-chu">Trang Chủ</a>
                <a class="nav-link" href="#quan-ly">Quản Lý Kỹ Năng</a>
                <a class="nav-link" href="#debug">Trang Debug</a>
            </div>
        </div>
    </nav>

    <div class="container my-5">
        
        <section id="trang-chu" class="mb-5">
            <h2 class="section-title text-primary">Trang Chủ</h2>
            <div class="row g-4 align-items-center">
                <div class="col-md-6">
                    <div class="card h-100 shadow-sm">
                        <div class="card-body">
                            <h5 class="card-title text-uppercase fw-bold">Công Nghệ Đang Học</h5>
                            <p class="card-text text-muted">Danh sách các công nghệ trọng tâm trong chương trình đào tạo hiện tại:</p>
                            <ul class="list-group list-group-flush">
                                <li class="list-group-item">🌐 Front-End Basics: HTML5, CSS3, JavaScript (ES6+)</li>
                                <li class="list-group-item">🎨 UI Framework: Bootstrap 5, Tailwind CSS</li>
                                <li class="list-group-item">🛠 Backend & Tools: Node.js, Git & GitHub</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <div class="col-md-6">
                    <div id="certCarousel" class="carousel slide shadow-sm rounded overflow-hidden" data-bs-ride="carousel">
                        <div class="carousel-inner">
                            <div class="carousel-item active">
                                <img src="https://images.unsplash.com/photo-1517694712202-14dd9538aa97?w=600&auto=format&fit=crop" class="d-block w-100" style="height: 300px; object-fit: cover;" alt="Yêu cầu cá nhân hóa">
                                <div class="carousel-caption d-none d-md-block bg-dark bg-opacity-50 rounded">
                                    <h5>Yêu cầu cá nhân hóa</h5>
                                    <p>Ảnh chụp em đang làm việc với máy tính tại phòng trường hoặc ở nhà.</p>
                                </div>
                            </div>
                            <div class="carousel-item">
                                <img src="https://images.unsplash.com/photo-1546410531-bb4caa6b424d?w=600&auto=format&fit=crop" class="d-block w-100" style="height: 300px; object-fit: cover;" alt="Chứng chỉ 1">
                                <div class="carousel-caption d-none d-md-block bg-dark bg-opacity-50 rounded">
                                    <h5>Chứng chỉ Hoàn thành Khóa học Front-End</h5>
                                    <p>Đạt loại Xuất sắc - Trường Đại học CNTT.</p>
                                </div>
                            </div>
                        </div>
                        <button class="carousel-control-prev" type="button" data-bs-target="#certCarousel" data-bs-slide="prev">
                            <span class="carousel-control-prev-icon" aria-hidden="true"></span>
                        </button>
                        <button class="carousel-control-next" type="button" data-bs-target="#certCarousel" data-bs-slide="next">
                            <span class="carousel-control-next-icon" aria-hidden="true"></span>
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <hr class="my-5">

        <section id="quan-ly" class="mb-5">
            <h2 class="section-title text-success">Quản Lý Kỹ Năng</h2>
            <div class="row g-4">
                <div class="col-lg-4">
                    <div class="card shadow-sm p-4">
                        <h4 class="mb-3 text-secondary">Thêm Kỹ Năng</h4>
                        <form id="skillForm">
                            <div class="mb-3">
                                <label class="form-label fw-semibold">Mã số sinh viên (Để kiểm tra logic)</label>
                                <input type="number" id="mssv" class="form-control" placeholder="Nhập MSSV của bạn" required>
                            </div>
                            <div class="mb-3">
                                <label class="form-label fw-semibold">Tên công nghệ</label>
                                <input type="text" id="techName" class="form-control" placeholder="Ví dụ: ReactJS, Java..." required>
                            </div>
                            <div class="mb-3">
                                <label class="form-label fw-semibold">Năm ban hành</label>
                                <input type="number" id="releaseYear" class="form-control" placeholder="Ví bg: 2015" required>
                            </div>
                            <div class="mb-3">
                                <label class="form-label fw-semibold">Mức độ (1-10): <span id="levelValue" class="text-primary fw-bold">5</span></label>
                                <input type="range" id="skillLevel" class="form-range" min="1" max="10" value="5" oninput="document.getElementById('levelValue').innerText = this.value">
                            </div>
                            <div class="mb-3">
                                <label class="form-label fw-semibold">Ghi chú</label>
                                <textarea id="note" class="form-control" rows="2" placeholder="Nhập ghi chú cá nhân..."></textarea>
                            </div>
                            <button type="submit" class="btn btn-success w-100 fw-bold">Thêm vào bảng</button>
                        </form>
                    </div>
                </div>
                <div class="col-lg-8">
                    <div class="card shadow-sm p-4">
                        <div class="d-flex justify-content-between align-items-center mb-3">
                            <h4 class="text-secondary mb-0">Danh Sách Ma Trận Kỹ Năng</h4>
                            <div id="alertContainer"></div>
                        </div>
                        <div class="table-responsive">
                            <table class="table table-striped table-hover align-middle border text-center">
                                <thead class="table-dark">
                                    <tr>
                                        <th>Tên công nghệ</th>
                                        <th>Năm ban hành</th>
                                        <th>Mức độ</th>
                                        <th>Ghi chú</th>
                                    </tr>
                                </thead>
                                <tbody id="skillTableBody">
                                    </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <hr class="my-5">

        <section id="debug" class="mb-5">
            <h2 class="section-title text-danger">Trang Debug</h2>
            <div class="card shadow-sm p-4">
                <p class="text-muted">Nhập nguyên văn đoạn mã lỗi đề bài cho vào ô bên trái, sửa lại cho đúng vào ô bên phải kèm chú thích giải thích lỗi sai.</p>
                <div class="row g-3">
                    <div class="col-md-6">
                        <label class="form-label fw-semibold text-danger">Đoạn mã lỗi (Gốc)</label>
                        <textarea class="form-control font-monospace bg-light" rows="12" readonly>
function addCourse(newCourse, list) {
    if (mssv % 2 !== 0) {
        list.push(newCourse);
    } else {
        list.unshift(newCourse);
    }
    renderTable(list);
}
                        </textarea>
                    </div>
                    <div class="col-md-6">
                        <label class="form-label fw-semibold text-success">Đoạn mã đã sửa hoàn chỉnh & Chú thích</label>
                        <textarea class="form-control font-monospace" rows="12" style="background-color: #f4fff4;">
function addCourse(newCourse, list, mssv) {
    // CHÚ THÍCH SỬA LỖI:
    // Lỗi 1: Biến 'mssv' chưa được định nghĩa trong phạm vi hàm hoặc truyền vào qua tham số -> Thêm 'mssv' vào tham số.
    // Lỗi 2: Logic đề bài yêu cầu: MSSV lẻ chèn vào đầu bảng (unshift), MSSV chẵn chèn vào cuối bảng (push).
    // Đoạn code cũ bị ngược logic yêu cầu định danh -> Cần đảo ngược lại hàm push/unshift như dưới đây:

    if (mssv % 2 !== 0) { 
        list.unshift(newCourse); // MSSV Lẻ: Chèn vào ĐẦU bảng (Yêu cầu đề bài)
    } else {
        list.push(newCourse);    // MSSV Chẵn: Chèn vào CUỐI bảng (Yêu cầu đề bài)
    }
    renderTable(list); 
}
                        </textarea>
                    </div>
                </div>
            </div>
        </section>

    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
    <script src="script.js"></script>
</body>
</html>
