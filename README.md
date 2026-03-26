#Introduce
This project is designed to construct a data lakehouse. This data lakehouse will enable organizations to store, manage, and analyze large datasets in a cost-effective, secure, and scalable manner. The data lakehouse will provide a centralized repository for all data, allowing users to easily access and query the data with a unified interface.

Minio will provide distributed object storage to store the data, Delta Lake will provide ACID-compliant transactions for managing the data, Spark will enable distributed computing for analytics, Presto will provide fast SQL queries, and Hive Metastore will provide a unified catalog for the data. This data lakehouse will enable organizations to quickly and easily access and analyze valuable data, allowing them to make better data-driven decisions.

# DataLakeHouse DataFlatform 


### System Architecture
![image](https://github.com/user-attachments/assets/a0c1c69b-9734-4179-afcf-2e4d4a285e09)
### Data Quality
<img width="1383" height="791" alt="image" src="https://github.com/user-attachments/assets/200fe7cf-4d4c-4a8e-90eb-0527516089d8" />


###### 🥉 𝗕𝗿𝗼𝗻𝘇𝗲 𝗟𝗮𝘆𝗲𝗿: Đây là nơi đầu tiên tiếp nhận dữ liệu thô. Có thể coi đây như là môi trường tự nhiên của dữ liệu, chưa được chạm vào và xử lý.
###### 🥈 𝗦𝗶𝗹𝘃𝗲𝗿 𝗟𝗮𝘆𝗲𝗿: Sau khi trải qua quá trình clean, validation và schema systematization, dữ liệu sẽ được chuyển đến Lớp Bạc. Tại đây, dữ liệu được mài giũa và chuẩn bị sẵn sàng để Analysis, trở thành nguồn tài nguyên đáng tin cậy cho những hiểu biết sâu sắc hơn.
###### 🥇 𝗚𝗼𝗹𝗱 𝗟𝗮𝘆𝗲𝗿: Đây là giai đoạn tinh chế cuối cùng, nơi dữ liệu được aggregated, modeled, and tailored (điều chỉnh) để phù hợp với các kịch bản kinh doanh khác nhau. Trong Lớp Vàng, dữ liệu đạt được giá trị cao nhất, trở thành nguồn tài nguyên trực tiếp và thiết yếu cho strategic decision-making.
#### Lakehouse Architecture:
![image](https://github.com/user-attachments/assets/46b2fef0-b101-4fac-95b0-7fe959fb4c4c )
#### Prepare infrastructure
docker compose up -d
# 1.WorkFlow
1. We use docker to containerize the application and dagster to orchestrate assets (as defined in dagster's documentation).
2. I am using the Olist e-commerce dataset from Kaggle, importing it into a MySQL database to simulate a real database.
3. In the data lake, we store data following the Medalion architecture as follows:
Bronze Layer: Storing raw data.
Silver Layer: Storing cleansed and conformed data.
Gold Layer: Storing curated business-level tables.
# 2.Loading Strategy
![image](https://github.com/user-attachments/assets/757b6ef2-84bf-4590-a2f5-f41e1d8f13ac )
Trong lĩnh vực cơ sở dữ liệu, các thuật ngữ "append", "overwrite", và "upsert" đều liên quan đến cách thức xử lý dữ liệu khi thêm mới hoặc cập nhật dữ liệu trong một tập hợp đã tồn tại. Dưới đây là sự khác biệt chính giữa chúng:

+ Append (Thêm mới):
Khi sử dụng chế độ append, dữ liệu mới được thêm vào cuối của tập hợp hiện có.
Không có sự thay đổi hoặc ghi đè vào dữ liệu đã tồn tại.
+ Overwrite (Ghi đè):
Trong chế độ ghi đè, dữ liệu mới sẽ ghi đè lên dữ liệu đã tồn tại trong tập hợp.
Dữ liệu hiện có sẽ bị thay thế hoàn toàn bằng dữ liệu mới.
+ Upsert (Kết hợp Cập nhật và Thêm mới):
Khi thực hiện upsert, hệ thống sẽ kiểm tra xem dữ liệu mới có tồn tại trong tập hợp hay không.
Nếu dữ liệu mới đã tồn tại, nó sẽ được cập nhật.
Nếu dữ liệu mới không tồn tại, nó sẽ được thêm mới vào tập hợp.
Về mặt chức năng, append giữ nguyên dữ liệu đã có và chỉ thêm mới dữ liệu mới, overwrite ghi đè hoàn toàn lên dữ liệu đã có, trong khi upsert kết hợp cả việc cập nhật và thêm mới.

Trong kiến trúc Data Lakehouse, có thể sử dụng các chiến lược khác nhau cho các lớp dữ liệu khác nhau như bạn đã nêu. Cụ thể:
![image](https://github.com/user-attachments/assets/e796ee53-d028-4e23-aef7-ad5c0891f75d)


+ Lớp Bronze:
Thường là lớp chứa dữ liệu gốc, raw data, không làm thay đổi dữ liệu đã có.
Thường sử dụng chiến lược append để thêm dữ liệu mới vào mà không làm thay đổi dữ liệu hiện có.
+ Lớp Silver:
Lớp này thường đã trải qua quá trình tiền xử lý và làm sạch dữ liệu.
Có thể sử dụng chiến lược overwrite để cập nhật dữ liệu trong lớp Silver bằng dữ liệu đã được xử lý mới nhất từ lớp Bronze.
+ Lớp Gold:
Đây thường là lớp dữ liệu đã được xử lý hoàn chỉnh và được sử dụng cho mục đích phân tích và báo cáo.
Có thể sử dụng chiến lược upsert để cập nhật dữ liệu trong lớp Gold, kết hợp cả việc cập nhật dữ liệu đã tồn tại và thêm mới dữ liệu khi cần thiết.


