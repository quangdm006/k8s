# KUBERNETES

**Microservice:**
- là một kiểu phát triển phần mềm, trong đó một ứng dụng lớn được xây dựng dưới dạng một tập hợp các dịch vụ nhỏ, độc lập, có khả năng triển khai, quản lý và vận hành riêng biệt.

**Hạ tầng k8s:**

![K8s Cluster](assets/images/k8s_cluster.png)
- Control Plane: bộ não của k8s, nới quản lí toàn bộ cụm, quyết định nơi chạy ứng dụng và giám sát trạng thái hệ thống.
- kube-api-server : là cổng giao tiếp trung tâm của k8s , tất cả các yêu cầu đều đi qua đây, đảm nhận việc xác thực, ủy quyền và xác minh dữ liệu.
- etcd: là cơ sở dữ liệu key-value lưu trữ toàn bộ trạng thái của cluster , giống như bộ nhớ của k8s
- kube-scheduler : quyết định pod nào sẽ chạy trên node nào
- kube-controller-manager : Chạy các controller để duy trì trạng thái mong muốn của hệ thống
- cloud-controller-manager :
  - Dành cho cluster chạy trên môi trường Cloud Provider (như AWS, GCP, Azure…).
  - Kết nối tới Cloud Provider API để quản lý tài nguyên cloud như load balancer, volume, IP,...
- Node:
  - Các node này thực hiện công việc chính — chạy các pod (ứng dụng của bạn).
- kubelet:
  - là agent chạy trên từng node
  - giao tiếp với kube-apiserver để nhận lệnh
  - giám sát tình trạng container, đảm bảo pod chạy đúng cấu hình
- kube-proxy:
  - quản lí networking trên node
  - thực hiện việc chuyển tiếp lưu lượng đến các pod

**Luồng hoạt động**
- Người dùng gửi yêu cầu qua kube-apiserver
- etcd lưu trạng thái cluster
- controller-manager đảm bảo trạng thái thực tế bằng trạng thái mong muốn
- kubelet trên node nhận lệnh tạo pod
- kube-proxy xử lí lưu lượng đến / đi từ pod
- Nếu chạy trên cloud , cloud-controller-manager làm việc với Cloud Provider API.