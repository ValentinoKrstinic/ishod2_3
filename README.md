# ishod2_3

git clone https://github.com/ValentinoKrstinic/ishod2_3.git

cd ishod2_3
cd frontend
npm i -g @quasar/cli
npm init quasar

quasar new page PozdravPage.vue

http://localhost:9000/#/pozdrav

npm install express
npm install cors
npm install body-parser

#za postman
POST    http://localhost:3000/zbroji
raw JSON

{
    "broj1" : 3,
    "broj2" : 2
}

body:
5

u terminalu -> Rezultat: 5

![postman](image.png)