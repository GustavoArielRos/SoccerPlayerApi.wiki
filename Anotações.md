
        USANDO O STORED PROCEDURES

Introduzindo o banco de dados que nos vamos usar

Para a procedure story eu tenho que criar um novo controlador, uma interface(em data) e um Repository(em data)
     
Basicamente o stored procedure tem que ter sua propria controller, seu proprio repositorio(“banco de dados”) e sua propria interface do repositório(la é criado o nome dos métodos)

CADA MÉTODO NA INTERFACE É UMA STORE PROCEDURE

![image](https://github.com/user-attachments/assets/0fe91f3b-73b4-4ed5-a3b9-b85ea2bb88d8)



em Program , temos que delimitar  que esse repositorio vai usar essa interface 

![image](https://github.com/user-attachments/assets/ed21c8f2-5ff4-4056-bdd1-b5fe51fe504d)



CRIANDO AS STORE PROCEDURES NO BANCO DE DADOS


vamos criar a primeira store procedure

![image](https://github.com/user-attachments/assets/a4cb8a74-12c2-4db2-9842-abf68d5f7855)


agora vamos adicionar isso em uma api, o endpoint executara essa store procedure


![image](https://github.com/user-attachments/assets/cb716239-26ba-4020-865c-0931134a47a4)

![image](https://github.com/user-attachments/assets/e22e75b6-5d45-44f8-ba7b-080628f02640)


 e basicamente é isso:
temos a controle(onde tem os endpoints no qual roda o método(que esta na interface do repositorio que usa a stored procedure)
temos o repositório(onde esta construida o método que roda o store procedure)
temos a interface do repositorio( onde basicamente tem o nome do método que roda a store procedure)






AGORA VAMOS FAZER DA GETPLAYERLIST

a procedure é essa

![image](https://github.com/user-attachments/assets/73e0994b-5925-4129-bde5-5a6701ebcdea)



e o mesmo esquema para os outros

![image](https://github.com/user-attachments/assets/d2f59f41-2979-4c78-a114-b5ad45dfd09d)

![image](https://github.com/user-attachments/assets/608a41c3-6670-4ec9-bf83-0ca9f4444e7c)

![image](https://github.com/user-attachments/assets/893f4752-361b-4eed-874f-2d97804fb051)


![image](https://github.com/user-attachments/assets/beb6f57e-69e3-4b63-b530-e6135cf03a05)



RESUMO:

Controlador exclusivo para as store procedures
Uma store procedure tem seu proprio método
Uma interface de Repositorio(onde terá o nome dos métodos)
Um Repositorio no qual terá a lógica dos métodos


