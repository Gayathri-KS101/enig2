## Enigma - Local Setup (No Code Changes)

This guide sets up and runs the project locally on modern Linux without using system Python, sudo installs, or modifying the codebase. It uses an isolated Python 3.8 environment via micromamba and SQLite (no Postgres required).

### 0) Prerequisites
- Linux shell (bash)
- curl and tar available

All commands assume the repo root:



### 1) Install micromamba (no sudo)
```bash
mkdir -p "$HOME/micromamba-bin"
curl -Ls https://micro.mamba.pm/api/micromamba/linux-64/latest | \
  tar -xvj -C "$HOME/micromamba-bin" bin/micromamba

export MAMBA_ROOT_PREFIX="$HOME/micromamba"
```

You can optionally add the following to your shell to enable the `micromamba` command:
```bash
eval "$HOME/micromamba-bin/bin/micromamba shell hook -s bash"
```

### 2) Create a Python 3.8 environment
We will reference the environment by path so you don’t need to activate it.
```bash
ENV_PREFIX="$HOME/micromamba-envs/enigma38"

"$HOME/micromamba-bin/bin/micromamba" create -y -p "$ENV_PREFIX" -c conda-forge python=3.8
```

### 3) Install build tools compatible with legacy packages
```bash
MMRUN="\"$HOME/micromamba-bin/bin/micromamba\" run -p \"$ENV_PREFIX\""

eval $MMRUN python -m pip install 'pip<24' 'setuptools<58' 'wheel<0.38'
```

### 4) Install project requirements (skip psycopg2 build)
The repository pins an old `psycopg2` which may fail to build. We’ll install everything except that one and use SQLite locally.
```bash
eval $MMRUN sh -lc "grep -Ev '^(psycopg2==)' requirements.txt | pip install -r /dev/stdin"
```

### 5) Create a local `.env`
The project uses `django-environ` and reads `.env` automatically.
```bash
cat > .env << 'EOF'
DJANGO_SETTINGS_MODULE=config.settings.local
DJANGO_DEBUG=True
DATABASE_URL=sqlite:///$(pwd)/db.sqlite3
EOF
```

### 6) Run database migrations
```bash
eval $MMRUN env DJANGO_SETTINGS_MODULE=config.settings.local \
  DATABASE_URL=sqlite:///$(pwd)/db.sqlite3 DJANGO_DEBUG=True \
  python manage.py migrate
```

### 7) Initialize required data and create an admin user
The custom `User` model references `Phase` with a default id of 1. Ensure that exists first.
```bash
# Ensure Phase(id=1) exists
eval $MMRUN env DJANGO_SETTINGS_MODULE=config.settings.local \
  DATABASE_URL=sqlite:///$(pwd)/db.sqlite3 DJANGO_DEBUG=True \
  python manage.py shell -c "from enigma.oth.models import Phase; Phase.objects.get_or_create(id=1, defaults={'phase':1,'pool_qns':0,'max_qns':0}); print('Phase 1 ensured')"

# Create a superuser
eval $MMRUN env DJANGO_SETTINGS_MODULE=config.settings.local \
  DATABASE_URL=sqlite:///$(pwd)/db.sqlite3 DJANGO_DEBUG=True \
  python manage.py createsuperuser
```

### 8) Run the development server
```bash
eval $MMRUN env DJANGO_SETTINGS_MODULE=config.settings.local \
  DATABASE_URL=sqlite:///$(pwd)/db.sqlite3 DJANGO_DEBUG=True \
  python manage.py runserver 127.0.0.1:8000
```

Open `http://127.0.0.1:8000`.

---

## Optional: Configure Facebook login (allauth)
If the home page raises: `No Facebook app configured`, add a SocialApp in Django admin.

1. Go to `http://127.0.0.1:8000/admin/` and log in as the superuser.
2. Sites → ensure the default site domain is exactly `127.0.0.1:8000` (or whatever host:port you use).
3. Social accounts → Social applications → Add:
   - Provider: Facebook
   - Name: anything
   - Client id: your app id (or a dummy for local testing)
   - Secret key: your app secret (or a dummy for local testing)
   - Sites: select `127.0.0.1:8000`
4. In the Facebook developer console, add the redirect URL:
   `http://localhost:8000/accounts/facebook/login/callback/`

Note: In local debug, a dummy app works to clear template errors; real login requires valid keys.

---

## Common issuese

- "Couldn't import Django" or modules not found
  - You likely ran with the system Python. Use the exact `micromamba run` command shown above.

- ALLOWED_HOSTS error
  - Run on `127.0.0.1:8000` and ensure the Site domain matches exactly.

- psycopg2 build failures
  - We skip `psycopg2` and use SQLite locally. For Postgres, install a binary wheel compatible with your env or configure Postgres client headers and re-run `pip install psycopg2==2.7.7`.

---

## Quick command to run later
Use this one-liner anytime to start the app without activating anything:
```bash
/home/gayathri/micromamba-bin/bin/micromamba run -p /home/gayathri/micromamba-envs/enigma38 \
  env DJANGO_SETTINGS_MODULE=config.settings.local DATABASE_URL=sqlite:///$(pwd)/db.sqlite3 DJANGO_DEBUG=True \
  python manage.py runserver 127.0.0.1:8000
```


