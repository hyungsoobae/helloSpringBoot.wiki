조건1) Database name : helloProductDB-1492017
![2](https://user-images.githubusercontent.com/44521237/85867461-e4b98e80-b803-11ea-8dec-aaa3c9deb6d0.PNG)


조건2) Product Table 이름: productTable 
// workbench의 table 이름을 직접 수정해도 대문자가 표시되지 않았습니다.
![1](https://user-images.githubusercontent.com/44521237/85867388-c6ec2980-b803-11ea-9ecb-020239430546.PNG)
![3](https://user-images.githubusercontent.com/44521237/85867621-20ecef00-b804-11ea-901d-e789b81ca1ef.PNG)
![4](https://user-images.githubusercontent.com/44521237/85867684-3530ec00-b804-11ea-8174-2cc241be6d9f.PNG)


조건3) data.sql를 이용하여 미리 10개 이상의 Product 생성 
![5](https://user-images.githubusercontent.com/44521237/85867806-61e50380-b804-11ea-8471-488b8fd3ddbf.PNG)
![6](https://user-images.githubusercontent.com/44521237/85867811-64475d80-b804-11ea-8ba2-09b0ca1f7644.PNG)


조건4) Spring Security 기능은 사용하지 않음
![7](https://user-images.githubusercontent.com/44521237/85867916-8fca4800-b804-11ea-96d2-817a4273b766.PNG)

조건5) Postman을 활용하여 API 요청 및 응답 메시지를 보일 것

1) Main URL: http://localhost:9090/api/v1/ 
![home](https://user-images.githubusercontent.com/44521237/85868604-783f8f00-b805-11ea-8bf2-502b6f89e1e8.PNG)


2) API method 

Create/Add(POST): create new product
- POST http://localhost:9090/api/v1/products 
![create1](https://user-images.githubusercontent.com/44521237/85868066-c0aa7d00-b804-11ea-9285-534e1dcde17b.JPG)


Retrieve/Get (GET): 
- Get full list of products: http://localhost: 9090/api/v1/products 
![getAll](https://user-images.githubusercontent.com/44521237/85868142-dae45b00-b804-11ea-8590-c901b1f0d804.JPG)


- Get details of products with id=N: http://localhost:8080/api/v1/products/{id} 
![getId](https://user-images.githubusercontent.com/44521237/85868194-ecc5fe00-b804-11ea-804a-825f7af1a488.JPG)


- Fetch all products of a category: http://localhost:9090/api/v1/products/category/{category}
![getCategory](https://user-images.githubusercontent.com/44521237/85868267-036c5500-b805-11ea-8fda-3acdaff2137f.jpg)


Update (PUT): modify values of product with id=N : PUT http://localhost: 9090/api/v1/products/{id}
![put](https://user-images.githubusercontent.com/44521237/85868388-27c83180-b805-11ea-896b-759e49000fd5.JPG)


Delete (DELETE): delete product with id=N : DELETE http://localhost:9090/api/v1/products/{id}
![delete](https://user-images.githubusercontent.com/44521237/85868426-37477a80-b805-11ea-89cd-faad39d2ea8f.JPG)


3) Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡쳐해서 보여라. 
![actuator_mappings](https://user-images.githubusercontent.com/44521237/85868643-8c838c00-b805-11ea-961b-e45230b1a720.JPG)
