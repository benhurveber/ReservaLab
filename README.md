# ReservaLab

Sistema web para reserva de laboratórios do campus, feito para a disciplina de Desenvolvimento de Sistemas 1 (IFRS Campus Restinga).

- **Back-end:** API REST com Django REST Framework (`backend/`), que guarda laboratórios e reservas e impede reservas com horários sobrepostos.
- **Front-end:** aplicação Next.js + Tailwind CSS (`frontend/`), que mostra a agenda de cada laboratório e permite criar, editar e cancelar reservas.

O navegador conversa apenas com o Next.js (porta 3000). Quem conversa com o Django (porta 8000) é o servidor do Next.js, por isso não é necessário configurar CORS.

## Pré-requisitos

| Ferramenta | Versão |
|---|---|
| Python | 3.13 |
| Node.js | 20.9 ou superior (usado: 22) |
| Git | qualquer versão recente |

## Estrutura do projeto

```
reservalab/
├── backend/     # Django + DRF
└── frontend/    # Next.js + Tailwind CSS
```

## Como rodar

São necessários **dois terminais**: um para o back-end e outro para o front-end. Comece pelo back-end.

### 1. Clonar o repositório

```bash
git clone <URL-DO-REPOSITORIO>
cd reservalab
```

### 2. Back-end (Django)

```bash
cd backend
```

**Criar e ativar o ambiente virtual**

```bash
python -m venv .venv
```

Ativar:

```bash
# Windows (PowerShell)
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate
```

> No Windows, se o PowerShell bloquear a ativação, execute uma vez:
> `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

**Instalar as dependências**

```bash
pip install -r requirements.txt
```

**Criar o banco de dados (migrations)**

```bash
python manage.py migrate
```

**Carregar os laboratórios iniciais (fixture)**

```bash
python manage.py loaddata laboratorios
```

**(Opcional) Criar um superusuário para acessar o admin**

```bash
python manage.py createsuperuser
```

**Iniciar o servidor**

```bash
python manage.py runserver
```

A API ficará disponível em http://127.0.0.1:8000/api/ e o admin em http://127.0.0.1:8000/admin/.

Deixe este terminal aberto.

### 3. Front-end (Next.js)

Abra um **novo terminal**, na raiz do projeto:

```bash
cd frontend
npm install
npm run dev
```

Acesse http://localhost:3000.

> O front-end procura a API em `http://127.0.0.1:8000/api` por padrão. Se o Django estiver em outro endereço, crie o arquivo `frontend/.env.local` com:
>
> ```
> API_URL=http://127.0.0.1:8000/api
> ```

## Testes automatizados (back-end)

Com o ambiente virtual ativo, dentro de `backend/`:

```bash
python manage.py test reservas
```

## Verificar o build do front-end

```bash
cd frontend
npm run build
```

## Regras de negócio

- A data da reserva não pode estar no passado.
- A hora de fim deve ser posterior à hora de início.
- Não pode haver duas reservas no mesmo laboratório, na mesma data, com horários que se sobrepõem. Reservas que apenas se encostam (uma termina às 10h e outra começa às 10h) são permitidas.

## Endpoints da API

| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/laboratorios/` | Lista os laboratórios |
| GET | `/api/laboratorios/<id>/` | Detalha um laboratório |
| GET | `/api/reservas/` | Lista reservas (filtros opcionais: `?laboratorio=1&data=AAAA-MM-DD`) |
| POST | `/api/reservas/` | Cria uma reserva |
| GET | `/api/reservas/<id>/` | Detalha uma reserva |
| PUT/PATCH | `/api/reservas/<id>/` | Edita uma reserva |
| DELETE | `/api/reservas/<id>/` | Cancela uma reserva |

## Problemas comuns

- **A tela do front-end mostra "Não foi possível carregar os dados":** o Django não está rodando. Inicie o `runserver` e clique em "Tentar novamente".
- **A lista de laboratórios está vazia:** a fixture não foi carregada. Rode `python manage.py loaddata laboratorios`.
- **`python` ou `pip` não encontrados:** confirme que o ambiente virtual está ativo (o prompt mostra `(.venv)`).
- **Erro de versão do Node:** verifique com `node --version` (mínimo 20.9).

## Autor

<Seu nome> · IFRS Campus Restinga · Tecnologia em Análise e Desenvolvimento de Sistemas
