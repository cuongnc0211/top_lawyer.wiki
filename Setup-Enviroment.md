I. Tạo DB trên MySQL:
`mysql -u root -p` - nhập password máy tính
 
tạo DB: `CREATE DATABASE top_lawyer_development;`
 - quit bằng ctrl + C

II. cài biến môi trường
`bundle install`

>  thêm vào file cònig/application.yml

DATABASE_NAME: top_lawyer_development
DATABASE_USERNAME: root
DATABASE_PASSWORD: javier@123
DATABASE_HOSTNAME: localhost