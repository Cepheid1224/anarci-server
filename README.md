# ANARCI API Server

항체 서열 분석을 위한 ANARCI API 서버

## 🚀 Features

- Kabat numbering scheme
- Heavy/Light chain 지원
- CDR 및 Framework 영역 자동 식별
- 배치 분석 지원
- CORS 활성화 (웹 앱에서 사용 가능)

## 📡 API Endpoints

### Health Check
```bash
GET /health
```

### Single Sequence Analysis
```bash
POST /api/analyze
Content-Type: application/json

{
  "sequence": "QVQLQQSGAELVR...",
  "chain": "H",
  "scheme": "kabat"
}
```

### Batch Analysis
```bash
POST /api/batch
Content-Type: application/json

{
  "sequences": [
    {
      "name": "Ab1",
      "sequence": "QVQLQ...",
      "chain": "H"
    }
  ]
}
```

## 🛠️ Deployment

### Render
1. Fork this repository
2. Sign up at [render.com](https://render.com)
3. Create new Web Service
4. Connect GitHub repository
5. Deploy!

### Local Development
```bash
docker build -t anarci-server .
docker run -p 10000:10000 anarci-server
```

## 📝 License

MIT License