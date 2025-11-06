# Propozycje Ulepszeń Projektu Gerite

## Spis Treści
1. [Krytyczne Problemy Bezpieczeństwa](#1-krytyczne-problemy-bezpieczeństwa)
2. [Ulepszenia Architektury](#2-ulepszenia-architektury)
3. [Poprawa Jakości Kodu](#3-poprawa-jakości-kodu)
4. [Optymalizacja Wydajności](#4-optymalizacja-wydajności)
5. [Rozwój Testów](#5-rozwój-testów)
6. [Modernizacja Technologii](#6-modernizacja-technologii)
7. [DevOps i Deployment](#7-devops-i-deployment)
8. [Nowe Funkcjonalności](#8-nowe-funkcjonalności)
9. [Plan Wdrożenia](#9-plan-wdrożenia)

---

## 1. Krytyczne Problemy Bezpieczeństwa

### 🔴 PRIORYTET KRYTYCZNY - Do Natychmiastowego Wdrożenia

#### 1.1 Hashowanie Haseł
**Problem:** Hasła przechowywane w bazie jako plain text
- **Lokalizacja:** `server/src/modules/auth/auth.service.ts:15`
- **Kod problematyczny:**
  ```typescript
  if (user && user.password === pass) // bezpośrednie porównanie
  ```
- **Ryzyko:** Całkowita kompromitacja kont użytkowników w przypadku wycieku bazy danych

**Rozwiązanie:**
```typescript
// Instalacja: npm install bcrypt @types/bcrypt
import * as bcrypt from 'bcrypt';

// Przy rejestracji
async register(userDto: CreateUserDto) {
  const saltRounds = 10;
  const hashedPassword = await bcrypt.hash(userDto.password, saltRounds);
  const user = new this.userModel({
    ...userDto,
    password: hashedPassword
  });
  return user.save();
}

// Przy logowaniu
async validateUser(username: string, pass: string): Promise<any> {
  const user = await this.usersService.findByName(username);
  if (user && await bcrypt.compare(pass, user.password)) {
    const { password, ...result } = user;
    return result;
  }
  return null;
}
```

#### 1.2 Zmienne Środowiskowe dla Wrażliwych Danych
**Problem:** JWT secret i MongoDB URI zahardkodowane w kodzie
- **Lokalizacja:** `server/src/common/constants.ts`
- **Kod problematyczny:**
  ```typescript
  export const JWT_SECRET = 'askdj3j3kjhks1';
  export const DB_URI = 'mongodb://localhost/gerite';
  ```

**Rozwiązanie:**
```typescript
// Instalacja: npm install @nestjs/config
// server/.env
JWT_SECRET=wygeneruj_silny_losowy_klucz_64_znaki_min
JWT_EXPIRATION=3600
DB_URI=mongodb://localhost:27017/gerite
DB_USER=gerite_user
DB_PASSWORD=silne_haslo
PORT=3000
NODE_ENV=development

// server/src/common/constants.ts
export const JWT_SECRET = process.env.JWT_SECRET || (() => {
  throw new Error('JWT_SECRET not defined');
})();
export const DB_URI = process.env.DB_URI || 'mongodb://localhost:27017/gerite';
export const JWT_EXPIRATION = process.env.JWT_EXPIRATION || '3600s';

// app.module.ts
import { ConfigModule } from '@nestjs/config';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: '.env',
    }),
    // ... inne moduły
  ],
})
```

**Generowanie silnego JWT secret:**
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

#### 1.3 Walidacja Inputów
**Problem:** Brak walidacji danych wejściowych, tylko podstawowe sprawdzenie
- **Ryzyko:** Injection attacks, złe dane w bazie, crash aplikacji

**Rozwiązanie:**
```typescript
// Instalacja: npm install class-validator class-transformer

// server/src/modules/users/dto/user.dto.ts
import { IsString, IsEmail, MinLength, MaxLength, Matches } from 'class-validator';

export class CreateUserDto {
  @IsString()
  @MinLength(3)
  @MaxLength(20)
  @Matches(/^[a-zA-Z0-9_]+$/, {
    message: 'Username can only contain letters, numbers and underscores'
  })
  readonly username: string;

  @IsEmail()
  readonly email: string;

  @IsString()
  @MinLength(8)
  @MaxLength(128)
  @Matches(/((?=.*\d)|(?=.*\W+))(?![.\n])(?=.*[A-Z])(?=.*[a-z]).*$/, {
    message: 'Password must contain uppercase, lowercase, and number/special character'
  })
  readonly password: string;

  @IsString()
  @MaxLength(500)
  readonly avatarUrl: string;
}

// main.ts - włączenie globalnej walidacji
import { ValidationPipe } from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.useGlobalPipes(new ValidationPipe({
    whitelist: true,  // usuwa nieznane pola
    forbidNonWhitelisted: true,  // zwraca błąd dla nieznanych pól
    transform: true,  // automatyczna transformacja typów
  }));
  // ...
}
```

#### 1.4 Naprawa Sprawdzania Uprawnień
**Problem:** Sprawdzenie uprawnień nie zatrzymuje wykonania
- **Lokalizacja:** `server/src/modules/boards/boards.service.ts:43-45`
- **Kod problematyczny:**
  ```typescript
  if(`${board.createdBy}` !== createdBy) {
    console.log('No permission');
    // BRAK throw - kontynuuje i usuwa cudze tablice!
  }
  ```

**Rozwiązanie:**
```typescript
import { ForbiddenException, NotFoundException } from '@nestjs/common';

async deleteBoard(boardId: string, createdBy: string): Promise<any> {
  const board = await this.boardModel.findById(boardId);

  if (!board) {
    throw new NotFoundException(`Board with ID ${boardId} not found`);
  }

  if (board.createdBy.toString() !== createdBy) {
    throw new ForbiddenException('You do not have permission to delete this board');
  }

  return this.boardModel.findByIdAndRemove(boardId);
}
```

#### 1.5 CORS Configuration
**Problem:** CORS włączony dla wszystkich domen
- **Lokalizacja:** `server/src/main.ts:9`

**Rozwiązanie:**
```typescript
// server/.env
ALLOWED_ORIGINS=http://localhost:8080,https://yourdomain.com

// main.ts
app.enableCors({
  origin: process.env.ALLOWED_ORIGINS?.split(',') || 'http://localhost:8080',
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization'],
});
```

#### 1.6 Rate Limiting
**Problem:** Limit 500 requestów na 15 minut jest zbyt wysoki

**Rozwiązanie:**
```typescript
// main.ts
import * as rateLimit from 'express-rate-limit';

app.use(
  rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minut
    max: 100, // limit 100 requestów na IP
    message: 'Too many requests from this IP, please try again later',
    standardHeaders: true,
    legacyHeaders: false,
  })
);

// Dodatkowy rate limiting dla auth endpoints
app.use('/auth/login', rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5, // tylko 5 prób logowania na 15 minut
  message: 'Too many login attempts, please try again later'
}));
```

#### 1.7 Sanityzacja HTML
**Problem:** v-html użyte bez sanityzacji, ryzyko XSS
- **Lokalizacja:** `client/src/components/List.vue:51`

**Rozwiązanie:**
```typescript
// Instalacja: npm install dompurify @types/dompurify
import DOMPurify from 'dompurify';

export default Vue.extend({
  methods: {
    textToHTML(text: string): string {
      const urlRegex = /(https?:\/\/[^\s]+)/g;
      const sanitizedText = DOMPurify.sanitize(text);
      return sanitizedText.replace(urlRegex, '<a href="$1" target="_blank">$1</a>');
    }
  }
});
```

---

## 2. Ulepszenia Architektury

### 2.1 Globalna Obsługa Błędów
**Cel:** Spójne odpowiedzi błędów w całej aplikacji

```typescript
// server/src/common/filters/http-exception.filter.ts
import { ExceptionFilter, Catch, ArgumentsHost, HttpException, HttpStatus } from '@nestjs/common';
import { Request, Response } from 'express';

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getResponse<Request>();

    const status = exception instanceof HttpException
      ? exception.getStatus()
      : HttpStatus.INTERNAL_SERVER_ERROR;

    const message = exception instanceof HttpException
      ? exception.getResponse()
      : 'Internal server error';

    response.status(status).json({
      statusCode: status,
      timestamp: new Date().toISOString(),
      path: request.url,
      message,
    });
  }
}

// main.ts
app.useGlobalFilters(new AllExceptionsFilter());
```

### 2.2 Logging System
**Cel:** Zastąpić console.log profesjonalnym systemem logowania

```typescript
// Instalacja: npm install winston nest-winston

// server/src/common/logger/logger.module.ts
import { Module } from '@nestjs/common';
import { WinstonModule } from 'nest-winston';
import * as winston from 'winston';

@Module({
  imports: [
    WinstonModule.forRoot({
      transports: [
        new winston.transports.Console({
          format: winston.format.combine(
            winston.format.timestamp(),
            winston.format.colorize(),
            winston.format.printf(({ timestamp, level, message, context }) => {
              return `${timestamp} [${context}] ${level}: ${message}`;
            }),
          ),
        }),
        new winston.transports.File({
          filename: 'logs/error.log',
          level: 'error',
        }),
        new winston.transports.File({
          filename: 'logs/combined.log',
        }),
      ],
    }),
  ],
})
export class LoggerModule {}

// Użycie w serwisach
import { Inject, Logger } from '@nestjs/common';
import { WINSTON_MODULE_PROVIDER } from 'nest-winston';

export class BoardsService {
  constructor(
    @Inject(WINSTON_MODULE_PROVIDER) private readonly logger: Logger,
  ) {}

  async createBoard(boardDto: CreateBoardDto) {
    this.logger.log('Creating new board', 'BoardsService');
    // ...
  }
}
```

### 2.3 DTOs - Poprawienie Typów
**Problem:** Typy number zamiast ObjectId/string

```typescript
// server/src/modules/cards/dto/card.dto.ts
import { IsString, IsMongoId, IsArray, IsBoolean, IsOptional, IsNumber, Min } from 'class-validator';
import { Types } from 'mongoose';

export class CreateCardDto {
  @IsString()
  readonly text: string;

  @IsMongoId()
  readonly boardId: Types.ObjectId;

  @IsMongoId()
  readonly listId: Types.ObjectId;

  @IsNumber()
  @Min(0)
  @IsOptional()
  readonly order?: number;

  @IsMongoId()
  readonly createdBy: Types.ObjectId;

  @IsArray()
  @IsMongoId({ each: true })
  @IsOptional()
  readonly members?: Types.ObjectId[];
}

export class UpdateCardDto {
  @IsString()
  @IsOptional()
  readonly text?: string;

  @IsMongoId()
  @IsOptional()
  readonly listId?: Types.ObjectId;

  @IsNumber()
  @Min(0)
  @IsOptional()
  readonly order?: number;
}

export class MoveCardDto {
  @IsMongoId()
  readonly cardId: Types.ObjectId;

  @IsMongoId()
  readonly targetListId: Types.ObjectId;

  @IsNumber()
  @Min(0)
  readonly newOrder: number;
}
```

### 2.4 Middleware dla Autoryzacji
**Cel:** Odkomentować i zaimplementować middleware

```typescript
// server/src/common/middleware/auth.middleware.ts
import { Injectable, NestMiddleware, UnauthorizedException } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';
import { JwtService } from '@nestjs/jwt';

@Injectable()
export class AuthMiddleware implements NestMiddleware {
  constructor(private jwtService: JwtService) {}

  use(req: Request, res: Response, next: NextFunction) {
    const token = req.headers.authorization?.split(' ')[1];

    if (!token) {
      throw new UnauthorizedException('No token provided');
    }

    try {
      const decoded = this.jwtService.verify(token);
      req['user'] = decoded;
      next();
    } catch (error) {
      throw new UnauthorizedException('Invalid token');
    }
  }
}

// server/src/common/middleware/logger.middleware.ts
import { Injectable, NestMiddleware, Logger } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';

@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  private logger = new Logger('HTTP');

  use(req: Request, res: Response, next: NextFunction) {
    const { method, originalUrl, ip } = req;
    const userAgent = req.get('user-agent') || '';

    res.on('finish', () => {
      const { statusCode } = res;
      const contentLength = res.get('content-length');

      this.logger.log(
        `${method} ${originalUrl} ${statusCode} ${contentLength} - ${userAgent} ${ip}`
      );
    });

    next();
  }
}
```

### 2.5 Refaktoring Async Operations
**Problem:** forEach z async powoduje fire-and-forget, brak obsługi błędów

```typescript
// server/src/modules/lists/lists.service.ts
// PRZED (niepoprawne):
async updateOrdering(ordering: any, user: any) {
  ordering.forEach(async (element: any) => {
    await this.listModel.findByIdAndUpdate(element._id, { order: element.order });
  });
}

// PO (poprawne):
async updateOrdering(ordering: any[], user: any): Promise<void> {
  try {
    const updatePromises = ordering.map(element =>
      this.listModel.findByIdAndUpdate(
        element._id,
        { order: element.order },
        { new: true, runValidators: true }
      )
    );

    await Promise.all(updatePromises);
    this.logger.log(`Updated ordering for ${ordering.length} lists`, 'ListsService');
  } catch (error) {
    this.logger.error(`Failed to update list ordering: ${error.message}`, 'ListsService');
    throw new InternalServerErrorException('Failed to update list ordering');
  }
}
```

---

## 3. Poprawa Jakości Kodu

### 3.1 Usunięcie `any` Types
**Cel:** Pełne wykorzystanie TypeScript type safety

```typescript
// Definicja interfejsów
// server/src/common/interfaces/jwt-payload.interface.ts
export interface JwtPayload {
  username: string;
  sub: string; // user ID
  email: string;
}

// server/src/common/interfaces/ordering.interface.ts
export interface OrderingItem {
  _id: string;
  order: number;
}

// Użycie w serwisach
import { JwtPayload } from '@/common/interfaces/jwt-payload.interface';

async validateUser(username: string, pass: string): Promise<Omit<User, 'password'> | null> {
  // ...
}

async login(user: Omit<User, 'password'>): Promise<{ access_token: string }> {
  const payload: JwtPayload = {
    username: user.username,
    sub: user._id,
    email: user.email
  };
  return {
    access_token: this.jwtService.sign(payload),
  };
}
```

### 3.2 Usunięcie Console.log
**Akcja:** Zastąpić wszystkie console.log loggerem

```bash
# Znaleźć wszystkie console.log
grep -r "console.log" server/src
grep -r "console.log" client/src

# Lista do usunięcia/zastąpienia:
# - client/src/router/index.ts:33
# - client/src/views/Board.vue:128
# - client/src/components/List.vue
# - client/src/views/Login.vue
# - client/src/views/Register.vue
# - server/src/modules/boards/boards.service.ts
```

### 3.3 Константы zamiast Magic Numbers

```typescript
// server/src/common/constants.ts
export const AUTH_CONFIG = {
  JWT_EXPIRATION: '3600s',
  BCRYPT_SALT_ROUNDS: 10,
  PASSWORD_MIN_LENGTH: 8,
  PASSWORD_MAX_LENGTH: 128,
} as const;

export const RATE_LIMIT_CONFIG = {
  WINDOW_MS: 15 * 60 * 1000, // 15 minut
  MAX_REQUESTS: 100,
  AUTH_MAX_REQUESTS: 5,
} as const;

export const PAGINATION = {
  DEFAULT_PAGE: 1,
  DEFAULT_LIMIT: 20,
  MAX_LIMIT: 100,
} as const;
```

### 3.4 Dokumentacja API z Swagger

```typescript
// Instalacja: npm install @nestjs/swagger swagger-ui-express

// main.ts
import { SwaggerModule, DocumentBuilder } from '@nestjs/swagger';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  const config = new DocumentBuilder()
    .setTitle('Gerite API')
    .setDescription('Task Manager API Documentation')
    .setVersion('1.0')
    .addBearerAuth()
    .build();

  const document = SwaggerModule.createDocument(app, config);
  SwaggerModule.setup('api-docs', app, document);

  await app.listen(3000);
  console.log(`API Documentation: http://localhost:3000/api-docs`);
}

// Dodanie dekoratorów do kontrolerów
import { ApiTags, ApiOperation, ApiResponse, ApiBearerAuth } from '@nestjs/swagger';

@ApiTags('boards')
@ApiBearerAuth()
@Controller('boards')
export class BoardsController {
  @ApiOperation({ summary: 'Get all user boards' })
  @ApiResponse({ status: 200, description: 'Returns all boards for the user' })
  @ApiResponse({ status: 401, description: 'Unauthorized' })
  @Get()
  async getBoards(@Request() req) {
    // ...
  }
}
```

---

## 4. Optymalizacja Wydajności

### 4.1 Paginacja
**Cel:** Ograniczenie ilości danych zwracanych w jednym requescie

```typescript
// server/src/common/dto/pagination.dto.ts
import { IsOptional, IsNumber, Min, Max } from 'class-validator';
import { Type } from 'class-transformer';

export class PaginationDto {
  @IsOptional()
  @Type(() => Number)
  @IsNumber()
  @Min(1)
  page?: number = 1;

  @IsOptional()
  @Type(() => Number)
  @IsNumber()
  @Min(1)
  @Max(100)
  limit?: number = 20;
}

// server/src/modules/boards/boards.service.ts
async getBoards(userId: string, paginationDto: PaginationDto) {
  const { page = 1, limit = 20 } = paginationDto;
  const skip = (page - 1) * limit;

  const [boards, total] = await Promise.all([
    this.boardModel
      .find({ createdBy: userId })
      .select('-__v')
      .sort({ createdAt: -1 })
      .skip(skip)
      .limit(limit)
      .lean()
      .exec(),
    this.boardModel.countDocuments({ createdBy: userId })
  ]);

  return {
    data: boards,
    pagination: {
      page,
      limit,
      total,
      totalPages: Math.ceil(total / limit),
      hasNextPage: page * limit < total,
      hasPrevPage: page > 1,
    }
  };
}
```

### 4.2 Indeksy Bazy Danych
**Cel:** Przyspieszenie zapytań

```typescript
// server/src/modules/boards/schemas/schema.ts
export const BoardSchema = new mongoose.Schema({
  name: { type: String, required: true },
  slug: { type: String, required: true },
  createdBy: {
    type: mongoose.Schema.Types.ObjectId,
    required: true,
    index: true  // już jest
  },
  members: [{ type: mongoose.Schema.Types.ObjectId }],
  background: { type: String, required: true },
  createdAt: { type: Date, default: Date.now },
});

// Dodatkowe indeksy
BoardSchema.index({ createdBy: 1, createdAt: -1 }); // compound index dla sortowania
BoardSchema.index({ slug: 1 });

// server/src/modules/lists/scheme/schema.ts
ListSchema.index({ boardId: 1, order: 1 }); // szybkie pobieranie list dla tablicy
ListSchema.index({ archived: 1 }); // filtrowanie zarchiwizowanych

// server/src/modules/cards/scheme/schema.ts
CardSchema.index({ listId: 1, order: 1 }); // szybkie pobieranie kart dla listy
CardSchema.index({ boardId: 1 });
CardSchema.index({ archived: 1 });
```

### 4.3 Optymalizacja Zapytań

```typescript
// Użycie .lean() dla read-only queries
async getBoards(userId: string): Promise<Board[]> {
  return this.boardModel
    .find({ createdBy: userId })
    .select('name slug background createdAt members') // tylko potrzebne pola
    .lean() // zwraca plain JS object, szybsze niż Mongoose Document
    .exec();
}

// Użycie .select() do ograniczenia pól
async getCardsByList(boardId: string, listId: string): Promise<Card[]> {
  return this.cardModel
    .find({ boardId, listId, archived: false })
    .select('-__v -archived') // wyklucz niepotrzebne pola
    .sort({ order: 1 })
    .lean()
    .exec();
}

// Aggregation pipeline dla złożonych operacji
async getBoardStats(boardId: string) {
  return this.cardModel.aggregate([
    { $match: { boardId: new Types.ObjectId(boardId), archived: false } },
    { $group: {
      _id: '$listId',
      count: { $sum: 1 },
      members: { $addToSet: '$members' }
    }},
    { $lookup: {
      from: 'lists',
      localField: '_id',
      foreignField: '_id',
      as: 'listInfo'
    }}
  ]);
}
```

### 4.4 Caching Strategy

```typescript
// Instalacja: npm install cache-manager cache-manager-redis-store

// server/src/common/cache/cache.module.ts
import { CacheModule, Module } from '@nestjs/common';
import * as redisStore from 'cache-manager-redis-store';

@Module({
  imports: [
    CacheModule.register({
      store: redisStore,
      host: process.env.REDIS_HOST || 'localhost',
      port: process.env.REDIS_PORT || 6379,
      ttl: 300, // 5 minut default
    }),
  ],
  exports: [CacheModule],
})
export class CacheConfigModule {}

// Użycie w kontrolerach
import { CacheKey, CacheTTL, UseInterceptors, CacheInterceptor } from '@nestjs/common';

@Controller('boards')
@UseInterceptors(CacheInterceptor)
export class BoardsController {
  @Get()
  @CacheKey('user_boards')
  @CacheTTL(300) // cache na 5 minut
  async getBoards(@Request() req) {
    return this.boardsService.getBoards(req.user.userId);
  }
}
```

---

## 5. Rozwój Testów

### 5.1 Unit Tests - Auth Service

```typescript
// server/src/modules/auth/auth.service.spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { AuthService } from './auth.service';
import { UsersService } from '../users/users.service';
import { JwtService } from '@nestjs/jwt';
import * as bcrypt from 'bcrypt';

describe('AuthService', () => {
  let service: AuthService;
  let usersService: UsersService;
  let jwtService: JwtService;

  const mockUser = {
    _id: '507f1f77bcf86cd799439011',
    username: 'testuser',
    email: 'test@example.com',
    password: '$2b$10$hashedPassword',
    avatarUrl: 'http://example.com/avatar.jpg',
  };

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        AuthService,
        {
          provide: UsersService,
          useValue: {
            findByName: jest.fn(),
            create: jest.fn(),
          },
        },
        {
          provide: JwtService,
          useValue: {
            sign: jest.fn().mockReturnValue('mock-jwt-token'),
          },
        },
      ],
    }).compile();

    service = module.get<AuthService>(AuthService);
    usersService = module.get<UsersService>(UsersService);
    jwtService = module.get<JwtService>(JwtService);
  });

  it('should be defined', () => {
    expect(service).toBeDefined();
  });

  describe('validateUser', () => {
    it('should return user without password when credentials are valid', async () => {
      jest.spyOn(usersService, 'findByName').mockResolvedValue(mockUser);
      jest.spyOn(bcrypt, 'compare').mockImplementation(() => Promise.resolve(true));

      const result = await service.validateUser('testuser', 'password123');

      expect(result).toEqual({
        _id: mockUser._id,
        username: mockUser.username,
        email: mockUser.email,
        avatarUrl: mockUser.avatarUrl,
      });
      expect(result.password).toBeUndefined();
    });

    it('should return null when password is invalid', async () => {
      jest.spyOn(usersService, 'findByName').mockResolvedValue(mockUser);
      jest.spyOn(bcrypt, 'compare').mockImplementation(() => Promise.resolve(false));

      const result = await service.validateUser('testuser', 'wrongpassword');

      expect(result).toBeNull();
    });

    it('should return null when user does not exist', async () => {
      jest.spyOn(usersService, 'findByName').mockResolvedValue(null);

      const result = await service.validateUser('nonexistent', 'password123');

      expect(result).toBeNull();
    });
  });

  describe('login', () => {
    it('should return access token', async () => {
      const user = { ...mockUser };
      delete user.password;

      const result = await service.login(user);

      expect(result).toEqual({ access_token: 'mock-jwt-token' });
      expect(jwtService.sign).toHaveBeenCalledWith({
        username: user.username,
        sub: user._id,
        email: user.email,
      });
    });
  });

  describe('register', () => {
    it('should hash password and create user', async () => {
      const createUserDto = {
        username: 'newuser',
        email: 'new@example.com',
        password: 'Password123!',
        avatarUrl: 'http://example.com/avatar.jpg',
      };

      jest.spyOn(bcrypt, 'hash').mockImplementation(() => Promise.resolve('hashedPassword'));
      jest.spyOn(usersService, 'create').mockResolvedValue({ ...createUserDto, password: 'hashedPassword' });

      await service.register(createUserDto);

      expect(bcrypt.hash).toHaveBeenCalledWith(createUserDto.password, 10);
      expect(usersService.create).toHaveBeenCalledWith({
        ...createUserDto,
        password: 'hashedPassword',
      });
    });
  });
});
```

### 5.2 E2E Tests

```typescript
// server/test/auth.e2e-spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { INestApplication } from '@nestjs/common';
import * as request from 'supertest';
import { AppModule } from './../src/app.module';

describe('Authentication (e2e)', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  describe('/auth/register (POST)', () => {
    it('should register a new user', () => {
      return request(app.getHttpServer())
        .post('/auth/register')
        .send({
          username: 'testuser',
          email: 'test@example.com',
          password: 'Password123!',
          avatarUrl: 'http://example.com/avatar.jpg',
        })
        .expect(201)
        .expect((res) => {
          expect(res.body).toHaveProperty('username', 'testuser');
          expect(res.body).not.toHaveProperty('password');
        });
    });

    it('should fail with weak password', () => {
      return request(app.getHttpServer())
        .post('/auth/register')
        .send({
          username: 'testuser2',
          email: 'test2@example.com',
          password: '123',
          avatarUrl: 'http://example.com/avatar.jpg',
        })
        .expect(400);
    });
  });

  describe('/auth/login (POST)', () => {
    it('should login with valid credentials', () => {
      return request(app.getHttpServer())
        .post('/auth/login')
        .send({
          username: 'testuser',
          password: 'Password123!',
        })
        .expect(200)
        .expect((res) => {
          expect(res.body).toHaveProperty('access_token');
        });
    });

    it('should fail with invalid credentials', () => {
      return request(app.getHttpServer())
        .post('/auth/login')
        .send({
          username: 'testuser',
          password: 'wrongpassword',
        })
        .expect(401);
    });
  });
});
```

### 5.3 Frontend Tests

```typescript
// client/tests/unit/Login.spec.ts
import { shallowMount } from '@vue/test-utils';
import Login from '@/views/Login.vue';
import axios from 'axios';

jest.mock('axios');
const mockedAxios = axios as jest.Mocked<typeof axios>;

describe('Login.vue', () => {
  it('renders login form', () => {
    const wrapper = shallowMount(Login, {
      mocks: {
        $router: {
          push: jest.fn(),
        },
      },
    });
    expect(wrapper.find('form').exists()).toBe(true);
    expect(wrapper.find('input[type="text"]').exists()).toBe(true);
    expect(wrapper.find('input[type="password"]').exists()).toBe(true);
  });

  it('calls login API on form submit', async () => {
    const mockResponse = {
      data: {
        access_token: 'mock-token',
        username: 'testuser',
      },
    };
    mockedAxios.post.mockResolvedValue(mockResponse);

    const wrapper = shallowMount(Login, {
      mocks: {
        $router: {
          push: jest.fn(),
        },
      },
    });

    wrapper.setData({
      username: 'testuser',
      password: 'password123',
    });

    await wrapper.find('form').trigger('submit.prevent');

    expect(mockedAxios.post).toHaveBeenCalledWith('/auth/login', {
      username: 'testuser',
      password: 'password123',
    });
  });
});
```

---

## 6. Modernizacja Technologii

### 6.1 Aktualizacja Dependencji

```json
// server/package.json - aktualizowane wersje
{
  "dependencies": {
    "@nestjs/common": "^10.0.0",
    "@nestjs/core": "^10.0.0",
    "@nestjs/platform-express": "^10.0.0",
    "@nestjs/mongoose": "^10.0.0",
    "@nestjs/jwt": "^10.0.0",
    "@nestjs/passport": "^10.0.0",
    "@nestjs/config": "^3.0.0",
    "mongoose": "^7.0.0",
    "passport": "^0.6.0",
    "passport-jwt": "^4.0.1",
    "passport-local": "^1.0.0",
    "bcrypt": "^5.1.0",
    "class-validator": "^0.14.0",
    "class-transformer": "^0.5.1",
    "helmet": "^7.0.0",
    "express-rate-limit": "^7.0.0"
  },
  "devDependencies": {
    "@nestjs/cli": "^10.0.0",
    "@nestjs/testing": "^10.0.0",
    "typescript": "^5.0.0",
    "@types/node": "^20.0.0",
    "jest": "^29.0.0",
    "ts-jest": "^29.0.0",
    "eslint": "^8.0.0",
    "prettier": "^3.0.0"
  }
}

// client/package.json - aktualizowane wersje
{
  "dependencies": {
    "vue": "^3.3.0",
    "vue-router": "^4.2.0",
    "vuex": "^4.1.0",
    "vuetify": "^3.3.0",
    "axios": "^1.4.0",
    "vue-i18n": "^9.2.0",
    "core-js": "^3.30.0"
  },
  "devDependencies": {
    "@vue/cli-service": "^5.0.0",
    "typescript": "^5.0.0",
    "@vue/test-utils": "^2.3.0",
    "jest": "^29.0.0"
  }
}
```

**Kroki migracji:**
```bash
# Backend
cd server
npm outdated  # sprawdzenie przestarzałych pakietów
npm install -g npm-check-updates
ncu -u  # aktualizacja package.json
npm install
npm run test  # sprawdzenie czy wszystko działa

# Frontend - Migracja Vue 2 → Vue 3
cd client
vue create temp-project --preset vue3
# Porównać konfigurację i migrować stopniowo
```

### 6.2 Migracja Vue 2 → Vue 3 (Composition API)

```typescript
// PRZED (Vue 2 Options API) - client/src/views/Dashboard.vue
export default Vue.extend({
  data() {
    return {
      boards: [],
      loading: false,
    };
  },
  mounted() {
    this.loadBoards();
  },
  methods: {
    async loadBoards() {
      this.loading = true;
      try {
        const response = await axios.get('/boards');
        this.boards = response.data;
      } catch (error) {
        console.error(error);
      } finally {
        this.loading = false;
      }
    },
  },
});

// PO (Vue 3 Composition API)
import { defineComponent, ref, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import axios from 'axios';

export default defineComponent({
  name: 'Dashboard',
  setup() {
    const router = useRouter();
    const boards = ref([]);
    const loading = ref(false);

    const loadBoards = async () => {
      loading.value = true;
      try {
        const response = await axios.get('/boards');
        boards.value = response.data;
      } catch (error) {
        console.error(error);
      } finally {
        loading.value = false;
      }
    };

    onMounted(() => {
      loadBoards();
    });

    return {
      boards,
      loading,
      loadBoards,
    };
  },
});
```

### 6.3 TypeScript Strict Mode

```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "alwaysStrict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noPropertyAccessFromIndexSignature": true
  }
}
```

---

## 7. DevOps i Deployment

### 7.1 Docker Configuration

```dockerfile
# server/Dockerfile
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

FROM node:18-alpine

WORKDIR /app

COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./

EXPOSE 3000

CMD ["node", "dist/main"]
```

```dockerfile
# client/Dockerfile
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  mongodb:
    image: mongo:6
    container_name: gerite-mongodb
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db
    environment:
      MONGO_INITDB_DATABASE: gerite
    networks:
      - gerite-network

  redis:
    image: redis:7-alpine
    container_name: gerite-redis
    ports:
      - "6379:6379"
    networks:
      - gerite-network

  server:
    build:
      context: ./server
      dockerfile: Dockerfile
    container_name: gerite-server
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
      DB_URI: mongodb://mongodb:27017/gerite
      JWT_SECRET: ${JWT_SECRET}
      REDIS_HOST: redis
      REDIS_PORT: 6379
    depends_on:
      - mongodb
      - redis
    networks:
      - gerite-network

  client:
    build:
      context: ./client
      dockerfile: Dockerfile
    container_name: gerite-client
    ports:
      - "80:80"
    depends_on:
      - server
    networks:
      - gerite-network

volumes:
  mongodb_data:

networks:
  gerite-network:
    driver: bridge
```

```bash
# Uruchomienie
docker-compose up -d

# Logi
docker-compose logs -f

# Zatrzymanie
docker-compose down
```

### 7.2 GitHub Actions CI/CD

```yaml
# .github/workflows/ci.yml
name: CI/CD

on:
  push:
    branches: [master, develop]
  pull_request:
    branches: [master]

jobs:
  test-backend:
    runs-on: ubuntu-latest

    services:
      mongodb:
        image: mongo:6
        ports:
          - 27017:27017

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
          cache-dependency-path: server/package-lock.json

      - name: Install dependencies
        working-directory: ./server
        run: npm ci

      - name: Run linter
        working-directory: ./server
        run: npm run lint

      - name: Run tests
        working-directory: ./server
        run: npm run test:cov

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./server/coverage/lcov.info

  test-frontend:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
          cache-dependency-path: client/package-lock.json

      - name: Install dependencies
        working-directory: ./client
        run: npm ci

      - name: Run linter
        working-directory: ./client
        run: npm run lint

      - name: Run tests
        working-directory: ./client
        run: npm run test:unit

      - name: Build
        working-directory: ./client
        run: npm run build

  build-and-push:
    needs: [test-backend, test-frontend]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/master'

    steps:
      - uses: actions/checkout@v3

      - name: Login to DockerHub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push server
        uses: docker/build-push-action@v4
        with:
          context: ./server
          push: true
          tags: yourusername/gerite-server:latest

      - name: Build and push client
        uses: docker/build-push-action@v4
        with:
          context: ./client
          push: true
          tags: yourusername/gerite-client:latest
```

### 7.3 Environment Configuration

```bash
# server/.env.example
NODE_ENV=development
PORT=3000

# Database
DB_URI=mongodb://localhost:27017/gerite
DB_USER=
DB_PASSWORD=

# JWT Configuration
JWT_SECRET=generate-secure-random-string-64-chars-minimum
JWT_EXPIRATION=3600

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# CORS
ALLOWED_ORIGINS=http://localhost:8080,https://yourdomain.com

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX=100
```

```bash
# client/.env.example
VUE_APP_API_URL=http://localhost:3000
VUE_APP_I18N_LOCALE=en
VUE_APP_I18N_FALLBACK_LOCALE=en
```

### 7.4 Monitoring i Observability

```typescript
// Instalacja: npm install @nestjs/terminus @nestjs/axios

// server/src/health/health.controller.ts
import { Controller, Get } from '@nestjs/common';
import { HealthCheck, HealthCheckService, MongooseHealthIndicator } from '@nestjs/terminus';

@Controller('health')
export class HealthController {
  constructor(
    private health: HealthCheckService,
    private db: MongooseHealthIndicator,
  ) {}

  @Get()
  @HealthCheck()
  check() {
    return this.health.check([
      () => this.db.pingCheck('database'),
    ]);
  }
}
```

**Prometheus Metrics:**
```typescript
// Instalacja: npm install @willsoto/nestjs-prometheus prom-client

// server/src/app.module.ts
import { PrometheusModule } from '@willsoto/nestjs-prometheus';

@Module({
  imports: [
    PrometheusModule.register({
      path: '/metrics',
      defaultMetrics: {
        enabled: true,
      },
    }),
    // ...
  ],
})
export class AppModule {}
```

---

## 8. Nowe Funkcjonalności

### 8.1 Soft Delete dla Board Archiving

```typescript
// server/src/modules/boards/boards.service.ts
async archiveBoard(boardId: string, userId: string): Promise<Board> {
  const board = await this.boardModel.findById(boardId);

  if (!board) {
    throw new NotFoundException('Board not found');
  }

  if (board.createdBy.toString() !== userId) {
    throw new ForbiddenException('No permission to archive this board');
  }

  board.archived = true;
  board.archivedAt = new Date();
  return board.save();
}

async restoreBoard(boardId: string, userId: string): Promise<Board> {
  const board = await this.boardModel.findById(boardId);

  if (!board || !board.archived) {
    throw new NotFoundException('Archived board not found');
  }

  if (board.createdBy.toString() !== userId) {
    throw new ForbiddenException('No permission to restore this board');
  }

  board.archived = false;
  board.archivedAt = null;
  return board.save();
}

async getArchivedBoards(userId: string): Promise<Board[]> {
  return this.boardModel
    .find({ createdBy: userId, archived: true })
    .sort({ archivedAt: -1 })
    .lean()
    .exec();
}
```

### 8.2 Card Comments

```typescript
// server/src/modules/comments/schemas/comment.schema.ts
import * as mongoose from 'mongoose';

export const CommentSchema = new mongoose.Schema({
  text: { type: String, required: true, maxlength: 2000 },
  cardId: { type: mongoose.Schema.Types.ObjectId, required: true, ref: 'cards', index: true },
  createdBy: { type: mongoose.Schema.Types.ObjectId, required: true, ref: 'users' },
  createdAt: { type: Date, default: Date.now },
  updatedAt: { type: Date },
  edited: { type: Boolean, default: false },
});

CommentSchema.index({ cardId: 1, createdAt: -1 });

export interface Comment extends mongoose.Document {
  text: string;
  cardId: mongoose.Types.ObjectId;
  createdBy: mongoose.Types.ObjectId;
  createdAt: Date;
  updatedAt?: Date;
  edited: boolean;
}
```

```typescript
// server/src/modules/comments/comments.service.ts
import { Injectable, NotFoundException, ForbiddenException } from '@nestjs/common';
import { InjectModel } from '@nestjs/mongoose';
import { Model } from 'mongoose';
import { Comment } from './schemas/comment.schema';
import { CreateCommentDto, UpdateCommentDto } from './dto/comment.dto';

@Injectable()
export class CommentsService {
  constructor(
    @InjectModel('comments') private commentModel: Model<Comment>,
  ) {}

  async create(commentDto: CreateCommentDto, userId: string): Promise<Comment> {
    const comment = new this.commentModel({
      ...commentDto,
      createdBy: userId,
    });
    return comment.save();
  }

  async getByCard(cardId: string): Promise<Comment[]> {
    return this.commentModel
      .find({ cardId })
      .populate('createdBy', 'username avatarUrl')
      .sort({ createdAt: 1 })
      .lean()
      .exec();
  }

  async update(commentId: string, updateDto: UpdateCommentDto, userId: string): Promise<Comment> {
    const comment = await this.commentModel.findById(commentId);

    if (!comment) {
      throw new NotFoundException('Comment not found');
    }

    if (comment.createdBy.toString() !== userId) {
      throw new ForbiddenException('You can only edit your own comments');
    }

    comment.text = updateDto.text;
    comment.edited = true;
    comment.updatedAt = new Date();

    return comment.save();
  }

  async delete(commentId: string, userId: string): Promise<void> {
    const comment = await this.commentModel.findById(commentId);

    if (!comment) {
      throw new NotFoundException('Comment not found');
    }

    if (comment.createdBy.toString() !== userId) {
      throw new ForbiddenException('You can only delete your own comments');
    }

    await this.commentModel.findByIdAndRemove(commentId);
  }
}
```

### 8.3 Activity Logs

```typescript
// server/src/modules/activity/schemas/activity.schema.ts
export const ActivitySchema = new mongoose.Schema({
  type: {
    type: String,
    required: true,
    enum: ['board.created', 'board.updated', 'board.deleted', 'list.created', 'list.updated',
           'list.deleted', 'card.created', 'card.updated', 'card.moved', 'card.deleted',
           'comment.created', 'member.added', 'member.removed']
  },
  boardId: { type: mongoose.Schema.Types.ObjectId, required: true, ref: 'boards', index: true },
  userId: { type: mongoose.Schema.Types.ObjectId, required: true, ref: 'users' },
  data: { type: mongoose.Schema.Types.Mixed }, // dodatkowe dane o akcji
  createdAt: { type: Date, default: Date.now, index: true },
});

ActivitySchema.index({ boardId: 1, createdAt: -1 });
```

### 8.4 OAuth Integration (GitHub)

```typescript
// Instalacja: npm install passport-github2

// server/src/modules/auth/github.strategy.ts
import { Injectable } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { Strategy } from 'passport-github2';

@Injectable()
export class GithubStrategy extends PassportStrategy(Strategy, 'github') {
  constructor() {
    super({
      clientID: process.env.GITHUB_CLIENT_ID,
      clientSecret: process.env.GITHUB_CLIENT_SECRET,
      callbackURL: process.env.GITHUB_CALLBACK_URL,
      scope: ['user:email'],
    });
  }

  async validate(accessToken: string, refreshToken: string, profile: any): Promise<any> {
    const { id, username, emails, photos } = profile;
    const user = {
      githubId: id,
      username: username,
      email: emails[0].value,
      avatarUrl: photos[0].value,
    };
    return user;
  }
}
```

### 8.5 WebSocket Support dla Real-time Updates

```typescript
// Instalacja: npm install @nestjs/websockets @nestjs/platform-socket.io

// server/src/modules/boards/boards.gateway.ts
import {
  WebSocketGateway,
  WebSocketServer,
  SubscribeMessage,
  OnGatewayConnection,
  OnGatewayDisconnect,
} from '@nestjs/websockets';
import { Server, Socket } from 'socket.io';

@WebSocketGateway({ cors: true })
export class BoardsGateway implements OnGatewayConnection, OnGatewayDisconnect {
  @WebSocketServer()
  server: Server;

  handleConnection(client: Socket) {
    console.log(`Client connected: ${client.id}`);
  }

  handleDisconnect(client: Socket) {
    console.log(`Client disconnected: ${client.id}`);
  }

  @SubscribeMessage('joinBoard')
  handleJoinBoard(client: Socket, boardId: string) {
    client.join(`board:${boardId}`);
    console.log(`Client ${client.id} joined board ${boardId}`);
  }

  @SubscribeMessage('leaveBoard')
  handleLeaveBoard(client: Socket, boardId: string) {
    client.leave(`board:${boardId}`);
  }

  // Emit events to all clients in a board room
  emitCardCreated(boardId: string, card: any) {
    this.server.to(`board:${boardId}`).emit('cardCreated', card);
  }

  emitCardUpdated(boardId: string, card: any) {
    this.server.to(`board:${boardId}`).emit('cardUpdated', card);
  }

  emitCardMoved(boardId: string, data: any) {
    this.server.to(`board:${boardId}`).emit('cardMoved', data);
  }
}
```

---

## 9. Plan Wdrożenia

### Faza 1: Krytyczne Bezpieczeństwo (1-2 tygodnie)
**Priorytet:** 🔴 KRYTYCZNY

- [ ] Implementacja bcrypt dla hashowania haseł
- [ ] Przeniesienie JWT secret do zmiennych środowiskowych
- [ ] Naprawa sprawdzania uprawnień w boards.service
- [ ] Dodanie class-validator do wszystkich DTOs
- [ ] Konfiguracja CORS z whitelist
- [ ] Zaostrzenie rate limiting
- [ ] Sanityzacja HTML w komponentach Vue

**Metryki sukcesu:**
- Wszystkie hasła zahashowane
- Brak zahardkodowanych sekretów
- 100% endpointów z walidacją input
- Testy bezpieczeństwa przechodzą

### Faza 2: Architektura i Jakość Kodu (2-3 tygodnie)
**Priorytet:** 🟠 WYSOKI

- [ ] Implementacja globalnego exception filtera
- [ ] Dodanie Winston loggera
- [ ] Usunięcie wszystkich `any` types
- [ ] Refaktoring async operacji (forEach → Promise.all)
- [ ] Dodanie middleware (auth, logger)
- [ ] Poprawienie typów w DTOs
- [ ] Usunięcie console.log

**Metryki sukcesu:**
- Zero `console.log` w produkcji
- <5 użyć `any` w kodzie
- Wszystkie async operacje z error handling
- Linter przechodzi bez błędów

### Faza 3: Testy (2-3 tygodnie)
**Priorytet:** 🟠 WYSOKI

- [ ] Unit testy dla AuthService (z bcrypt)
- [ ] Unit testy dla wszystkich serwisów
- [ ] E2E testy dla critical paths
- [ ] Frontend unit testy dla komponentów
- [ ] Konfiguracja CI/CD z testami
- [ ] Coverage >80%

**Metryki sukcesu:**
- Code coverage >80%
- CI/CD pipeline działa
- Wszystkie critical paths pokryte E2E

### Faza 4: Wydajność (1-2 tygodnie)
**Priorytet:** 🟡 ŚREDNI

- [ ] Dodanie paginacji do wszystkich list
- [ ] Implementacja indeksów MongoDB
- [ ] Optymalizacja zapytań (.lean(), .select())
- [ ] Dodanie Redis cache
- [ ] Implementacja lazy loading na frontendzie

**Metryki sukcesu:**
- Czas ładowania <2s dla dashboardu
- Zapytania DB <100ms
- Cache hit ratio >70%

### Faza 5: DevOps (1-2 tygodnie)
**Priorytet:** 🟡 ŚREDNI

- [ ] Dockerfile dla server i client
- [ ] docker-compose.yml
- [ ] GitHub Actions CI/CD
- [ ] Health checks endpoint
- [ ] Prometheus metrics
- [ ] Environment configuration

**Metryki sukcesu:**
- Deployment z docker-compose działa
- CI/CD automatycznie deployuje
- Monitoring w miejscu

### Faza 6: Modernizacja (3-4 tygodnie)
**Priorytet:** 🟢 NISKI

- [ ] Aktualizacja dependencji
- [ ] Migracja Vue 2 → Vue 3
- [ ] TypeScript strict mode
- [ ] ESLint strict rules
- [ ] Swagger documentation

**Metryki sukcesu:**
- Wszystkie dependencje aktualne
- Vue 3 Composition API w użyciu
- TypeScript strict mode włączony
- API docs dostępne

### Faza 7: Nowe Funkcjonalności (4-6 tygodni)
**Priorytet:** 🟢 NISKI

- [ ] Board archiving/restoration
- [ ] Card comments
- [ ] Activity logs
- [ ] OAuth login (GitHub)
- [ ] WebSocket real-time updates
- [ ] Public/private boards
- [ ] Image attachments
- [ ] User profile editing

**Metryki sukcesu:**
- Wszystkie funkcje z TODO zaimplementowane
- User acceptance tests przechodzą

---

## 10. Metryki i KPIs

### Metryki Bezpieczeństwa
- 🎯 Zero zahardkodowanych sekretów
- 🎯 100% endpointów z autoryzacją
- 🎯 100% inputów walidowanych
- 🎯 Zero SQL/NoSQL injection vulnerabilities
- 🎯 Zero XSS vulnerabilities

### Metryki Jakości Kodu
- 🎯 Code coverage >80%
- 🎯 <5 użyć `any` type
- 🎯 Zero `console.log` w production
- 🎯 Linter score 10/10
- 🎯 TypeScript strict mode enabled

### Metryki Wydajności
- 🎯 Dashboard load time <2s
- 🎯 API response time <200ms (p95)
- 🎯 Database query time <100ms (p95)
- 🎯 Cache hit ratio >70%

### Metryki Niezawodności
- 🎯 Uptime >99.9%
- 🎯 Error rate <0.1%
- 🎯 Zero critical bugs in production

---

## Podsumowanie

Ten dokument zawiera kompleksowe propozycje ulepszeń projektu Gerite, od krytycznych poprawek bezpieczeństwa po długoterminowe ulepszenia architektoniczne i nowe funkcjonalności.

**Rekomendowany priorytet:**
1. **Natychmiast:** Bezpieczeństwo (Faza 1) - 1-2 tygodnie
2. **Krótki termin:** Jakość kodu i testy (Fazy 2-3) - 4-6 tygodni
3. **Średni termin:** Wydajność i DevOps (Fazy 4-5) - 2-4 tygodnie
4. **Długi termin:** Modernizacja i nowe funkcje (Fazy 6-7) - 7-10 tygodni

**Szacowany czas całkowity:** 14-22 tygodnie (3-5 miesięcy) w zależności od zasobów.

---

*Dokument utworzony: 2025-11-06*
*Wersja: 1.0*
