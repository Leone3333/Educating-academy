# 📱 Educating Academy - App de Matrícula Escolar

Diante da popularização de aplicativos educacionais e empresas de EdTech, desenvolvi um projeto front-end de um aplicativo educacional voltado para o processo de matrícula online de alunos da educação infantil ao fundamental.

## 🔧 Tecnologias Utilizadas

- **HTML5**
- **CSS3**
- **JavaScript**
- **Node.js**
- **Apache Cordova** – para empacotamento e geração de APK Android

## 🎯 Objetivo

Oferecer uma interface intuitiva e acessível para pais ou responsáveis realizarem a matrícula de seus filhos diretamente pelo celular.

## ✨ Funcionalidades

- Interface 100% responsiva e adaptada para dispositivos móveis
- Splash screen e ícone personalizados com identidade visual exclusiva
- Formulários com validação de dados:
  - Nome do aluno e responsável
  - CPF
  - Idade
  - Upload de documentos
- Animações suaves e navegação fluida
- Design autoral com foco em usabilidade

## 🎨 Paleta de Cores

| Cor         | Hex       |
|-------------|-----------|
| Rosa escuro | `#b42276` |
| Rosa        | `#cd348c` |
| Rosa claro  | `#ed5aae` |
| Branco      | `#f1f1f1` |
| Preto       | `#262626` |


## 📦 Build com Cordova

O projeto foi empacotado com o **Apache Cordova** para gerar um **APK Android** funcional e testado em dispositivos reais.

## 🚀 Como Executar

```bash
# Clonar o repositório
git clone https://github.com/seu-usuario/educating-academy.git

# Entrar na pasta
cd educating-academy

# Instalar dependências (se houver)
npm install

# Rodar com o Cordova (após configurar)
cordova platform add android
cordova build android
cordova emulate android
