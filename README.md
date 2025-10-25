# NotesSync - .NET MAUI Mobile App

Aplicativo móvel multiplataforma criado com **.NET MAUI**, disponível para **Android e iOS**.  
Permite criar, editar e sincronizar notas com uma API RESTful, funcionando tanto online quanto offline.

---

## 🚀 Tecnologias
- C# / .NET 8
- .NET MAUI (XAML + MVVM)
- SQLite para armazenamento offline
- HttpClient para comunicação com API RESTful
- ASP.NET Core Web API (back-end opcional)
- MVVM + Data Binding
- Suporte a Android e iOS

---

## ⚙️ Funcionalidades
- CRUD completo de notas (criar, ler, atualizar, deletar)
- Sincronização automática com API quando online
- Armazenamento local offline com SQLite
- Categorias e tags para organizar notas
- Layout responsivo para smartphones e tablets
- Interface limpa e moderna com XAML

---

## 🧩 Como executar

```bash
# Clonar o repositório
git clone https://github.com/ajoao42/notessync-maui.git
cd notessync-maui

# Restaurar dependências
dotnet restore

# Executar no Android
dotnet build -t:Run -f net8.0-android

# Executar no iOS (macOS necessário)
dotnet build -t:Run -f net8.0-ios
