# App-gerenciamento-de-tarefas-cliente-
Aplicativo de gerenciamento de tarefas para clientes

Desenvolver uma API para um sistema de Gerenciamento de Tarefas em Node.js é um projeto interessante! Vamos esboçar as etapas principais e fornecer alguns exemplos de código.

### Estrutura do Projeto

1. **Configuração do Ambiente**
   - Node.js
   - Express
   - MongoDB (ou outro banco de dados)
   - Mongoose (para modelagem de dados)
   - JWT (para autenticação)

2. **Instalação das Dependências**
   ```bash
   mkdir task-manager-api
   cd task-manager-api
   npm init -y
   npm install express mongoose bcryptjs jsonwebtoken dotenv cors
   ```

3. **Estrutura de Diretórios**
   ```
   task-manager-api/
   ├── models/
   │   ├── User.js
   │   └── Task.js
   ├── routes/
   │   ├── auth.js
   │   └── tasks.js
   ├── middleware/
   │   └── auth.js
   ├── config/
   │   └── db.js
   ├── .env
   └── server.js
   ```

### Código Básico

#### 1. **Configuração da Conexão com o MongoDB (`config/db.js`)**
```javascript
const mongoose = require('mongoose');
const dotenv = require('dotenv');

dotenv.config();

const connectDB = async () => {
    try {
        await mongoose.connect(process.env.MONGO_URI, {
            useNewUrlParser: true,
            useUnifiedTopology: true,
        });
        console.log('MongoDB conectado');
    } catch (error) {
        console.error(`Erro ao conectar: ${error.message}`);
        process.exit(1);
    }
};

module.exports = connectDB;
```

#### 2. **Modelo de Usuário (`models/User.js`)**
```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const UserSchema = new mongoose.Schema({
    username: { type: String, required: true, unique: true },
    password: { type: String, required: true },
});

UserSchema.pre('save', async function(next) {
    if (!this.isModified('password')) return next();
    this.password = await bcrypt.hash(this.password, 10);
    next();
});

UserSchema.methods.matchPassword = async function(enteredPassword) {
    return await bcrypt.compare(enteredPassword, this.password);
};

module.exports = mongoose.model('User', UserSchema);
```

#### 3. **Modelo de Tarefa (`models/Task.js`)**
```javascript
const mongoose = require('mongoose');

const TaskSchema = new mongoose.Schema({
    title: { type: String, required: true },
    description: { type: String },
    status: { type: String, enum: ['pending', 'in progress', 'completed'], default: 'pending' },
    priority: { type: String, enum: ['low', 'medium', 'high'], default: 'medium' },
    assignedTo: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
    createdAt: { type: Date, default: Date.now },
});

module.exports = mongoose.model('Task', TaskSchema);
```

#### 4. **Rota de Autenticação (`routes/auth.js`)**
```javascript
const express = require('express');
const User = require('../models/User');
const jwt = require('jsonwebtoken');

const router = express.Router();

router.post('/register', async (req, res) => {
    const { username, password } = req.body;
    const user = new User({ username, password });
    await user.save();
    res.status(201).json({ message: 'Usuário criado com sucesso' });
});

router.post('/login', async (req, res) => {
    const { username, password } = req.body;
    const user = await User.findOne({ username });
    if (user && await user.matchPassword(password)) {
        const token = jwt.sign({ id: user._id }, process.env.JWT_SECRET);
        return res.json({ token });
    }
    res.status(401).json({ message: 'Credenciais inválidas' });
});

module.exports = router;
```

#### 5. **Rota de Tarefas (`routes/tasks.js`)**
```javascript
const express = require('express');
const Task = require('../models/Task');
const auth = require('../middleware/auth');

const router = express.Router();

router.use(auth);

router.post('/', async (req, res) => {
    const task = new Task(req.body);
    await task.save();
    res.status(201).json(task);
});

router.get('/', async (req, res) => {
    const tasks = await Task.find().populate('assignedTo', 'username');
    res.json(tasks);
});

// Detalhes e outras operações também podem ser implementadas...

module.exports = router;
```

#### 6. **Middleware de Autenticação (`middleware/auth.js`)**
```javascript
const jwt = require('jsonwebtoken');

const auth = (req, res, next) => {
    const token = req.header('Authorization');
    if (!token) return res.status(401).json({ message: 'Acesso negado' });

    try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        req.user = decoded;
        next();
    } catch (error) {
        res.status(400).json({ message: 'Token inválido' });
    }
};

module.exports = auth;
```

#### 7. **Início do Servidor (`server.js`)**
```javascript
const express = require('express');
const connectDB = require('./config/db');
const authRoutes = require('./routes/auth');
const taskRoutes = require('./routes/tasks');
const cors = require('cors');
const dotenv = require('dotenv');

dotenv.config();
connectDB();

const app = express();
app.use(cors());
app.use(express.json());

app.use('/api/auth', authRoutes);
app.use('/api/tasks', taskRoutes);

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
    console.log(`Servidor rodando na porta ${PORT}`);
});
```

### Conclusão

Essa estrutura básica fornece um ponto de partida sólido para um sistema de gerenciamento de tarefas. A partir daqui, você pode expandir a API com recursos adicionais, como edição e exclusão de tarefas, validações mais robustas e tratamento de erros.

### Próximos Passos
- Adicionar testes automatizados.
- Implementar funcionalidades de feedback e notificações.
- Criar uma interface front-end para interagir com a API.
