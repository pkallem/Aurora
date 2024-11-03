<p align="center">
  <img src="docs/media/banner.svg" alt="Aurora: a financial assistant you can talk to" width="100%">
</p>

<p align="center">
  <a href="https://hacknc-2024.devpost.com/"><img alt="HackNC 2024" src="https://img.shields.io/badge/HackNC_2024-4B9CD3?style=for-the-badge"></a>
  <img alt="Best Community Hack" src="https://img.shields.io/badge/Best_Community_Hack-d97706?style=for-the-badge">
  <img alt="Best Use of Terraform" src="https://img.shields.io/badge/Best_Use_of_Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white">
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black">
  <img alt="Three.js" src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white">
  <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge">
</p>

<p align="center">
  <a href="#demo">Demo</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="https://devpost.com/software/finance-nuk9id">Devpost</a>
</p>

Aurora is a financial literacy helper with a face. A retrieval-augmented agent answers money questions,
and a 3D avatar speaks with lip sync. Shown on an angled sheet of glass, it floats like a hologram.

## Demo

<!-- VIDEO: replace the link and thumbnail below to change the demo -->
<p align="center">
  <a href="https://youtu.be/Xv0s3F6HX6Y"><img src="docs/media/video.jpg" alt="Watch the demo on YouTube" width="720"></a>
  <br><sub><a href="https://youtu.be/Xv0s3F6HX6Y">▶ Watch the demo on YouTube</a></sub>
</p>

## Awards

- **Best Community Hack**, HackNC 2024
- **Best Use of Terraform**, HackNC 2024

## The hologram

<p align="center"><img src="docs/media/hologram.jpg" alt="The avatar reflected in the cardboard hologram rig" width="480"></p>

## How it works

```mermaid
flowchart LR
    U[Text or speech] --> W[React + Three.js avatar]
    W -- /synthesize --> V[Express voice server]
    V --> P[Amazon Polly: audio + visemes]
    Q[Question] -- /chat --> A[FastAPI + LangChain agent]
    A --> F[(FAISS index of finance articles)]
    A --> O[OpenAI gpt-4o-mini]
```

> [!NOTE]
> The avatar and the question-answering service are not connected in this code. The voice server's call to `/chat`
> is commented out, and it speaks a fixed sample answer about financial options.

## Project layout

| Path | What is in it |
|---|---|
| `backend/` | RAG service, scraped articles and the prebuilt FAISS index |
| `frontend/` | React avatar app |
| `frontend/avatar-backend/` | Speech synthesis server |
| `terraform/` | AWS VPC, load balancer and ECS cluster |

## Run it

**Question service** (needs an OpenAI key)

```bash
cd backend
pip install -r requirements.txt
export OPENAI_API_KEY=your-key
python main.py
curl -X POST localhost:8000/chat -H 'Content-Type: application/json' -d '{"query": "What is a Roth IRA?"}'
```

**Voice server** (needs AWS credentials with Polly access)

```bash
cd frontend/avatar-backend
npm install
node server.js
```

**Avatar**

```bash
cd frontend
npm install
npm run dev
```

**Infrastructure**

```bash
cd terraform
terraform init
terraform plan
```

## Known limitations

- Voice input fails on submit: the speech callback calls `handleRun()` without the form event it expects.
- Python dependencies are unpinned, and the code uses older LangChain imports, so recent releases may need pinning back.
- The Terraform task definition runs a plain `nginx` image, not this service. Its security group allows all inbound traffic, and `key_pair.tf` holds a hackathon-era SSH public key. Change both before applying.
