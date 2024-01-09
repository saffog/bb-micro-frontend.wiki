# TODO add spike freddy encapsulamiento
- urls investigacion
- url branch opcional

# TODO add spike santiago nestjs
- urls investigación
https://docs.nestjs.com/security/authentication
https://bluuweb.dev/nestjs/auth-jwt.html
https://github.com/bluuweb/nestjs-mysql-cats-backend-node-docker-tyorm/commit/4d2774569aba4ec8bab2044975a5cad9dd03c819

Servidor NestJs
Tener instalado Nodejs

Instalar Nestjs

`npm i -g @nestjs/cli`

Crear el proyecto
se añade --strict si se utiliza TypeScript  

`nest new “project-name” –-strict`


ejecutar en la terminal 
`nest g module auth`
`nest g controller auth`
`nest g service auth`
`nest g module users`
`nest g service users`

Instalar la dependencia

`npm install --save @nestjs/jwt`

ejemplo de autenticación 
https://docs.nestjs.com/security/authentication

***

Ejemplo 2 

Instalar Docker

`nest new “project-name” –-strict`

Eliminar el archivo app.service.ts y app.controller.ts

crear el archivo de Docker y ejecutarlo

> version: "3.8"
   services:
     mysql:
       image: mysql:8.0
       container_name: mysql_db
       restart: always
       environment:
         MYSQL_ROOT_PASSWORD: root
         MYSQL_DATABASE: db_baufest
         MYSQL_USER: user_baufest
         MYSQL_PASSWORD: root
       volumes:
         - ./mysql:/var/lib/mysql
       ports:
>       - "3307:3306"


`docker compose up -d`

tener un programa para visualizar la base de datos (dbeaver, tableplus, etc.)

modificar gitignore añadiendo
mysql

Instalar dependencias

`npm i class-validator class-transformer `

agregar en el main.ts 

>const app = await NestFactory.create(AppModule);

app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    })
> );


válida los datos de entrada, que no mande otros datos que no se están solicitando y que transforme los datos cada que pueda “Si se solicita un dato numérico, pero recibe un string lo va a transformar en un número”

instalar para poder conectar con la base de datos

`npm i @nestjs/typeorm typeorm mysql2`

modificar el archivo app.module.ts es donde va a tener la conexión con la base de datos

`import { Module } from "@nestjs/common";
import { TypeOrmModule } from "@nestjs/typeorm";

@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: "mysql",
      host: "localhost",
      port: 3307,
      username: "user_baufest",
      password: "root",
      database: "db_baufest",
      autoLoadEntities: true,
      synchronize: true,
    }),
  ],
  controllers: [],
  providers: [],
})
export class AppModule {}`

el comando --no-spec es para no crear los archivos de testing
`nest g res users --no-spec`

Si generar el CRUD

`nest g res auth --no-spec`

No generar el CRUD

`import { Column, DeleteDateColumn, Entity } from "typeorm";

@Entity()
export class User {
  @Column({ primary: true, generated: true })
  id: number;

  @Column({ length: 500 })
  name: string;

  @Column({ unique: true, nullable: false })
  email: string;

  @Column({ nullable: false })
  password: string;

  @Column({ default: "user" })
  rol: string;

  @DeleteDateColumn()
  deletedAt: Date;
}`


en los archivos users.module.ts se tiene que agregar el import con la entidad creada

`import { Module } from "@nestjs/common";
import { TypeOrmModule } from "@nestjs/typeorm";
import { User } from "./entities/user.entity";
import { UsersController } from "./users.controller";
import { UsersService } from "./users.service";

@Module({
  imports: [TypeOrmModule.forFeature([User])],
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}`

modificar users.services.ts

`import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import { User } from './entities/user.entity';


@Injectable()
export class UsersService {
  constructor(
   @InjectRepository(User)
   private readonly usersRepository: Repository<User>
 ) {}


 async create(createUserDto: CreateUserDto) {
   return await this.usersRepository.save(createUserDto);
 }


 async findOneByEmail(email: string) {
   return await this.usersRepository.findOneBy({ email });
 }


 findAll() {
   return 'This action returns all users';
 }


 findOne(id: number) {
   return 'This action returns a #${id} user';
 }


 update(id: number, updateUserDto: UpdateUserDto) {
   return 'This action updates a #${id} user';
 }


 remove(id: number) {
   return 'This action removes a #${id} user';
 }
}`

modificar create-user.dto.ts

`export class CreateUserDto {
   name: string;
   email: string;
   password: string;
}`

crear una carpeta dentro de la carpeta auth que se llame dto con dos archivos register.dto.ts y login.dto.ts

register.dto.ts

`import { Transform } from "class-transformer";
import { IsEmail, IsString, MinLength } from "class-validator";


export class RegisterDto {
 @IsString()
 @MinLength(1)
 name: string;


 @IsEmail()
 email: string;


 @IsString()
 @MinLength(6)
 @Transform(({ value }) => value.trim())
 password: string;
}`
 

login.dto.ts

`import { Transform } from "class-transformer";
import { IsEmail, IsString, MinLength } from "class-validator";


export class LoginDto {
 @IsEmail()
 email: string;


 @IsString()
 @MinLength(6)
 @Transform(({ value }) => value.trim())
 password: string;
}`


`npm install bcryptjs`

ejecutar la siguinete linea si manda un error
`npm install @types/bcryptjs`

`npm install @nestjs/jwt`

crear el archivo constants\jwt.constant.ts

`export const jwtConstants = {
   secret: "no utilizar en producción",
}; `

modificar auth.module.ts

`import { Module } from "@nestjs/common";
import { JwtModule } from "@nestjs/jwt";
import { UsersModule } from "src/users/users.module";
import { AuthController } from "./auth.controller";
import { AuthService } from "./auth.service";
import { jwtConstants } from "./constants/jwt.constant";


@Module({
 imports: [
   UsersModule,
   JwtModule.register({
     global: true,
     secret: jwtConstants.secret,
     signOptions: { expiresIn: "1d" },
   }),
 ],
 controllers: [AuthController],
 providers: [AuthService],
})
export class AuthModule {}`


modificar auth.service.ts

`import { BadRequestException, Injectable, UnauthorizedException } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import * as bcryptjs from 'bcryptjs';
import { UsersService } from 'src/users/users.service';
import { RegisterDto } from './dto/register.dto';
import { LoginDto } from './dto/login.dto';


@Injectable()
export class AuthService {
constructor(
   private readonly usersService: UsersService,
   private readonly jwtService: JwtService,
) {}


async register({ name, email, password }: RegisterDto) {
   const user = await this.usersService.findOneByEmail(email);


   if (user) {
   throw new BadRequestException('User already exists');
   }


   return await this.usersService.create({
   name,
   email,
   password: await bcryptjs.hash(password, 10),
   });
}


async login({ email, password }: LoginDto) {
   const user = await this.usersService.findOneByEmail(email);
   
if (!user) {
   throw new UnauthorizedException('email is wrong');
   }


   const isPasswordValid = await bcryptjs.compare(password, user.password);
   
if (!isPasswordValid) {
   throw new UnauthorizedException('password is wrong');
   }


   const payload = { email: user.email };
   const token = await this.jwtService.signAsync(payload);


   return {
   token,
   email,
   };
}
}`

`nest g guard auth/guard --no-spec`

modificar auth.guard.ts

`import { CanActivate, ExecutionContext, Injectable, UnauthorizedException } from "@nestjs/common";
import { JwtService } from "@nestjs/jwt";
import { Request } from "express";
import { jwtConstants } from "../constants/jwt.constant";


@Injectable()
export class AuthGuard implements CanActivate {
 constructor(private readonly jwtService: JwtService) {}


 async canActivate(context: ExecutionContext): Promise<boolean> {
   const request = context.switchToHttp().getRequest();
   const token = this.extractTokenFromHeader(request);


   if (!token) {
     throw new UnauthorizedException();
   }


   try {
     const payload = await this.jwtService.verifyAsync(token, {
       secret: jwtConstants.secret,
     });
     request.user = payload;
   } catch (error) {
     throw new UnauthorizedException();
   }


   return true;
 }


 private extractTokenFromHeader(request: Request) {
   const [type, token] = request.headers.authorization?.split(" ") ?? [];
   return type === "Bearer" ? token : undefined;
 }
}`

modificar auth.controller.ts

`import { Body, Controller, Get, HttpCode, HttpStatus, Post, UseGuards, Request } from "@nestjs/common";
import { LoginDto } from "./dto/login.dto";
import { RegisterDto } from "./dto/register.dto";
import { AuthService } from "./auth.service";
import { AuthGuard } from './guard/auth.guard';


@Controller("auth")
export class AuthController {
 constructor(private readonly authService: AuthService) {}


 @Post("register")
 register(@Body() registerDto: RegisterDto) {
   return this.authService.register(registerDto);
 }


 @HttpCode(HttpStatus.OK)
 @Post("login")
 login(@Body() loginDto: LoginDto) {
   return this.authService.login(loginDto);
 }


 @Get('profile')
 @UseGuards(AuthGuard)
 profile(@Request() req:any) {
   return req.user;
 }
}`

probar los endpoints con postman 

localhost:3000/auth/register
json 

`{
   "name": "Baufest",
   "email": "Baufest@Baufest.com",
   "password": "Baufest"
}`


localhost:3000/auth/login
json
`{
  "email":"Baufest@Baufest.com",
   "password":"Baufest"
}`

localhost:3000/auth/profile
Authorization 
Bearer Token 

con el token que regresó en el apartado del registrer

- url branch
https://github.com/saffog/bb-micro-frontend/tree/feature/server
***


# TODO add spike poncho eventos frontend para compartir datos entre mfs
- urls investigacion
- url branch opcional> 1. * 