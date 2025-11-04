# MemoryAid - AI-Powered Memory Assistant

MemoryAid is a full-stack web application that uses AI to capture, store, and retrieve visual memories. It simulates continuous photo capture, processes images with OpenAI, and provides intelligent search and chat capabilities.

## Features

- 🤖 **AI-Powered Memory Processing**: Uses OpenAI GPT for image summarization and embeddings
- 📸 **Simulated Photo Capture**: Automatic background capture simulation with configurable intervals
- 🔍 **Intelligent Search**: Find memories by timestamp or natural language queries
- 💬 **Chat Interface**: Ask questions about your memories in natural language
- 🗄️ **Vector Storage**: FAISS-based vector database for fast similarity search
- 🖼️ **Image Compression**: Automatic image optimization and storage
- 🐳 **Docker Ready**: Single command deployment with Docker
- ☁️ **Vercel Ready**: Deployable to Vercel with serverless functions

## Quick Start with Docker (Recommended)

### Prerequisites
- Docker and Docker Compose installed
- OpenAI API Key

### 1. Clone the Repository
```bash
git clone <your-repo>
cd memory_aid
```

### 2. Set Your OpenAI API Key
```bash
# Copy the environment template
cp docker.env .env

# Edit .env file and add your OpenAI API key
nano .env
```

**Only change this line:**
```env
OPENAI_API_KEY=your_actual_openai_api_key_here
```

### 3. Run with Single Command
```bash
# Make the run script executable
chmod +x run.sh

# Start the application
./run.sh
```

**Or use Docker Compose directly:**
```bash
docker-compose up --build
```

### 4. Access the Application
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8000
- **API Documentation**: http://localhost:8000/docs

## Manual Setup (Alternative)

### Prerequisites
- Python 3.8+
- Node.js 18+
- OpenAI API Key

### 1. Environment Configuration
```bash
cp docker.env .env
# Edit .env and add your OpenAI API key
```

### 2. Install Dependencies

#### Backend
```bash
cd api
pip install -r requirements.txt
```

#### Frontend
```bash
cd web
npm install
```

### 3. Run Locally

#### Backend (Terminal 1)
```bash
cd api
uvicorn main:app --reload --port 8000
```

#### Frontend (Terminal 2)
```bash
cd web
npm run dev
```

## Environment Variables

The application only requires **one environment variable**:

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `OPENAI_API_KEY` | Your OpenAI API key | ✅ **Yes** | - |

**Optional variables (all have sensible defaults):**
- `DEMO_MODE` - Enable demo mode (default: `true`)
- `CAPTURE_INTERVAL_SECONDS` - Capture interval (default: `30`)
- `MEMORY_API_KEY` - Backend auth token (default: `demo_key_12345`)

## API Endpoints

### Core Endpoints

- `POST /simulate/capture` - Trigger a simulated photo capture
- `GET /memory/search?timestamp=YYYY-MM-DDTHH:MM:SS` - Search memories by timestamp
- `GET /memory/{id}` - Get memory details by ID
- `POST /chat` - Chat with the memory assistant
- `GET /health` - Health check and statistics

### Example API Usage

#### Trigger Capture
```bash
curl -X POST "http://localhost:8000/simulate/capture" \
  -H "Authorization: Bearer demo_key_12345"
```

#### Search Memories
```bash
curl "http://localhost:8000/memory/search?timestamp=2024-01-15T14:30:00" \
  -H "Authorization: Bearer demo_key_12345"
```

#### Chat Query
```bash
curl -X POST "http://localhost:8000/chat" \
  -H "Authorization: Bearer demo_key_12345" \
  -H "Content-Type: application/json" \
  -d '{"message": "Where did I put my keys?"}'
```

## Docker Commands

### Build and Run
```bash
# Build and start
docker-compose up --build

# Run in background
docker-compose up -d --build

# Stop
docker-compose down

# View logs
docker-compose logs -f
```

### Manual Docker Commands
```bash
# Build image
docker build -t memoryaid .

# Run container
docker run -p 3000:3000 -p 8000:8000 \
  -e OPENAI_API_KEY=your_key_here \
  memoryaid
```

## Demo Mode

The application includes a demo mode that:
- Creates simulated captures every 30 seconds (configurable)
- Generates sample images with timestamps
- Provides immediate testing without real hardware

Demo mode is **enabled by default** and can be controlled via the `DEMO_MODE` environment variable.

## Testing

### Run Tests
```bash
cd api
pytest tests/
```

### Demo Script
```bash
python demo_run.py
```

## Vercel Deployment

### Option 1: Monorepo Deployment (Recommended)

1. **Connect Repository to Vercel**
   - Import your GitHub repository
   - Set root directory to `/web`
   - Framework preset: Next.js

2. **Configure Build Settings**
   ```
   Build Command: npm run build
   Output Directory: .next
   Install Command: npm install
   ```

3. **Add Environment Variables**
   - Go to Project Settings → Environment Variables
   - Add `OPENAI_API_KEY` with your actual key
   - Set `DEMO_MODE=true` for Vercel demo

4. **Configure Python Backend**
   - Create `/api` directory in Vercel
   - Add `vercel.json` configuration

### Vercel Configuration

The `vercel.json` file is already configured for monorepo deployment.

## Project Structure

```
memory_aid/
├── api/                 # FastAPI backend
│   ├── main.py         # Main application
│   ├── routers/        # API route handlers
│   ├── services/       # Business logic
│   ├── models/         # Data models
│   └── requirements.txt
├── web/                # Next.js frontend
│   ├── app/           # App router pages
│   ├── components/    # React components
│   ├── lib/           # Utilities
│   └── package.json
├── data/               # Data storage (created automatically)
├── tests/              # Test files
├── docker-compose.yml  # Docker Compose configuration
├── Dockerfile          # Multi-stage Docker build
├── docker-entrypoint.sh # Docker startup script
├── run.sh              # Simple run script
├── demo_run.py         # Demo script
└── README.md
```

## Troubleshooting

### Common Issues

1. **OpenAI API Errors**
   - Verify `OPENAI_API_KEY` is set correctly in `.env`
   - Check API key permissions and quota

2. **Docker Issues**
   - Ensure Docker and Docker Compose are installed
   - Check if ports 3000 and 8000 are available
   - Run `docker-compose logs` to view error logs

3. **Permission Issues**
   - Make run script executable: `chmod +x run.sh`
   - Check Docker permissions

4. **Port Conflicts**
   - Change ports in `docker-compose.yml` if needed
   - Stop other services using ports 3000/8000

### Performance Tips

- Use `DEMO_MODE=true` for faster testing
- Adjust `CAPTURE_INTERVAL_SECONDS` for development
- Monitor container resource usage with `docker stats`

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For issues and questions:
- Check the troubleshooting section
- Review API documentation at `/docs` when running
- Open an issue on GitHub

---

## ARM / Mobile / Meta Glasses Deployment (ARM-ready instructions)

This project is now prepared to run on ARM-based devices (Linux aarch64, Android via Termux, Meta Glasses that run Linux) by using a FAISS-free fallback and multi-arch Docker build instructions.

Summary of changes made for ARM compatibility:
- The FAISS dependency (`faiss-cpu`) was removed from the default Python requirements to avoid pip failing when no prebuilt wheel exists for ARM.
- `api/services/faiss_store.py` now tries to import FAISS and otherwise uses a NumPy-based brute-force fallback index. This makes the app runnable on low-power ARM devices at the cost of search performance for large datasets.

Recommendations for production / higher-performance on ARM:
- Install FAISS from conda-forge on supported ARM hosts, or build FAISS from source. See the FAISS docs: https://github.com/facebookresearch/faiss
- Consider replacing FAISS with an alternative ANN library that has prebuilt ARM wheels (for example, `annoy`, `nmslib`, or `hnswlib`) if FAISS build is not feasible.

Building multi-arch Docker images (recommended for Linux/ARM hosts):

1. Enable QEMU and buildx on your host (only required if building for a different architecture than your host):

```bash
# Register binfmt for QEMU (requires docker >=20.10 and qemu-user-static)
docker run --rm --privileged tonistiigi/binfmt:latest --install all

# Create and use a buildx builder
docker buildx create --use --name multiarch_builder
docker buildx inspect --bootstrap
```

2. Build a multi-arch image (example: amd64 and arm64):

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t youruser/memoryaid:latest --push .
```

3. Run the image on an ARM host (or emulator) using the `--platform` flag:

```bash
docker run --platform linux/arm64 -p 3000:3000 -p 8000:8000 youruser/memoryaid:latest
```

Notes for installing FAISS on ARM if you need high-performance search:
- Conda (recommended on Linux aarch64):

```bash
conda create -n memoryaid python=3.10
conda activate memoryaid
conda install -c conda-forge faiss-cpu
pip install -r api/requirements.txt
```

- Building from source: follow FAISS build docs. This is CPU-and time-intensive and may need extra dependencies (cmake, swig, libopenblas).

Running on Android / Termux (experimental):
- You can run the Python backend on Android devices using Termux. Steps:
   1. Install Termux and `pkg install python git clang`.
   2. Clone the repo into Termux storage and install pip dependencies (many packages may not have ARM wheels; remove or replace them as needed).
   3. Start the backend with `uvicorn main:app --port 8000 --host 0.0.0.0` and access the frontend separately (or build the frontend and serve it statically).

Meta Glasses / embedded Linux devices:
- If the device supports Docker/Podman, use the multi-arch image built above. If not, run the backend natively (install Python and dependencies). Use the NumPy fallback index unless FAISS is installed.

Testing / Emulation (QEMU):
- You can test container images locally via QEMU emulation using `docker buildx` (see steps above) or by running an ARM container image in QEMU.

Performance tips for ARM / mobile:
- Limit in-memory dataset sizes — the NumPy fallback is O(N) per query.
- Reduce embedding dimension or use smaller embedding models (or quantized models) where possible.
- Use hardware-friendly BLAS libraries (OpenBLAS) and enable vectorized math.
- Offload heavy work (embedding generation) to a cloud endpoint if the device can't handle it.

If you want, I can also:
- Add an optional requirements file `api/requirements-arm.txt` that documents a recommended conda installation for FAISS on aarch64, or
- Add an environment flag to force the NumPy fallback at startup.


**Note**: This is a demo application. For production use, implement proper security measures, data encryption, and consider privacy implications of storing personal images and memories.
