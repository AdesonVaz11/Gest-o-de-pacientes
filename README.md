# 🏥 Gestão de Pacientes

Um sistema completo de gestão de pacientes desenvolvido com **React** (frontend) e **Node.js/Express** (backend), com autenticação de utilizadores e banco de dados MySQL.

## ✨ Características

- ✅ **Autenticação Segura**: Registo e login com JWT
- ✅ **Gestão de Pacientes**: CRUD completo (Criar, Ler, Atualizar, Eliminar)
- ✅ **Perfil de Utilizador**: Visualizar e editar informações pessoais
- ✅ **Atendimentos**: Registar e acompanhar atendimentos de pacientes
- ✅ **Interface Responsiva**: Funciona em desktop e dispositivos móveis
- ✅ **Banco de Dados Relacional**: MySQL com Sequelize ORM

## 🛠️ Tecnologias Utilizadas

### Frontend
- **React 18**: Biblioteca JavaScript para construção de interfaces
- **React Router v6**: Navegação entre páginas
- **Axios**: Cliente HTTP para comunicação com a API
- **Bootstrap**: Framework CSS para design responsivo

### Backend
- **Node.js**: Runtime JavaScript no servidor
- **Express.js**: Framework web minimalista
- **Sequelize**: ORM para MySQL
- **JWT (jsonwebtoken)**: Autenticação segura
- **Bcrypt**: Hash de senhas
- **CORS**: Controle de acesso entre origens
- **Multer**: Upload de arquivos

### Banco de Dados
- **MySQL**: Sistema de gestão de base de dados relacional

## 📦 Instalação Rápida

### Pré-requisitos
- Node.js v14+
- MySQL v5.7+
- npm ou yarn

### Passos

1. **Clone ou extraia o projeto**
```bash
cd gestao-pacientes-final
```

2. **Configure o banco de dados** (veja TUTORIAL.md)

3. **Instale as dependências do backend**
```bash
cd backend
npm install
```

4. **Instale as dependências do frontend**
```bash
cd ../frontend
npm install
```

5. **Execute o backend** (em um terminal)
```bash
cd backend
npm start
```

6. **Execute o frontend** (em outro terminal)
```bash
cd frontend
npm start
```

7. **Aceda a aplicação**
- Frontend: http://localhost:3000
- Backend: http://localhost:8000

## 📖 Documentação Completa

Para instruções detalhadas de instalação e resolução de problemas, consulte o arquivo **[TUTORIAL.md](TUTORIAL.md)**.

## 📁 Estrutura do Projeto

```
gestao-pacientes-final/
├── backend/                 # API REST (Express.js)
│   ├── Controllers/        # Controladores da lógica de negócio
│   ├── Models/             # Modelos de dados
│   ├── routes/             # Definição de rotas
│   ├── db/                 # Configuração do banco de dados
│   ├── helpers/            # Funções auxiliares
│   ├── public/             # Arquivos estáticos
│   ├── package.json        # Dependências
│   └── index.js            # Ponto de entrada
├── frontend/               # Aplicação React
│   ├── src/
│   │   ├── pages/          # Páginas (Home, Login, Register, etc)
│   │   ├── components/     # Componentes reutilizáveis
│   │   ├── context/        # Context API para estado global
│   │   ├── hooks/          # Custom hooks
│   │   ├── utils/          # Funções auxiliares
│   │   ├── App.js          # Componente raiz
│   │   └── index.js        # Ponto de entrada
│   ├── package.json        # Dependências
│   └── public/             # Arquivos estáticos
├── TUTORIAL.md             # Tutorial de instalação detalhado
└── README.md               # Este arquivo
```

## 🔐 Segurança

- As senhas são hash com **bcrypt**
- Autenticação com **JWT** (tokens seguros)
- CORS configurado para controlar acesso
- Validação de entrada no backend

## 🚀 Próximos Passos

Após a instalação, você pode:

1. **Criar uma conta**: Aceda a página de registo
2. **Adicionar pacientes**: Navegue até "Adicionar Paciente"
3. **Gerenciar perfil**: Atualize suas informações pessoais
4. **Registar atendimentos**: Acompanhe os atendimentos dos pacientes

## 🐛 Resolução de Problemas

Se encontrar algum problema, consulte a seção "Resolução de Problemas" no **[TUTORIAL.md](TUTORIAL.md)**.

## 📝 Licença

Este projeto é fornecido como está, sem garantias. Use livremente para fins educacionais e comerciais.

## 👨‍💻 Autor

Desenvolvido como um sistema de gestão de pacientes.

---

**Divirta-se com o seu sistema de Gestão de Pacientes!** 🎉
