<div align="center">

# 🎮 Free Fire OB56 Player Information REST API

[![Free Fire OB56](https://img.shields.io/badge/Free_Fire-OB56_API-FF6600?style=for-the-badge&logo=garena&logoColor=white)](https://t.me/TribhujBhai)
[![Python Version](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Vercel Serverless](https://img.shields.io/badge/Vercel-Deployed-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com)
[![License](https://img.shields.io/badge/License-MIT-4CAF50?style=for-the-badge)](LICENSE)
[![Telegram Support](https://img.shields.io/badge/Telegram-@TribhujBhai-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/TribhujBhai)

*High-performance, ultra-fast, Vercel serverless-ready RESTful API to lookup complete Garena Free Fire player profiles, identity, rank scores, guild info, equipment, and match statistics for OB56.*

[Features](#-key-features) • [Endpoints](#-api-endpoints) • [Code Examples](#-integration-examples) • [JSON Schema](#-response-schema) • [Deployment](#-vercel-deployment) • [Developer](#-developer--support)

</div>

---

## 📌 Keywords & Metadata
`free-fire-api` `ff-player-info` `freefire-uid-lookup` `garena-freefire-ob56` `ff-stats-api` `free-fire-guild-lookup` `free-fire-account-inspector` `vercel-python-api` `flask-freefire` `riad-vai`

---

## ✨ Key Features

- ⚡ **Real-Time OB56 Protocol Support**: Connects directly to Garena Free Fire OB56 backend servers using binary Protobuf framing.
- 🆔 **Full Identity & Profile Breakdown**: Retrieves UID, In-Game Name, Server Region, Level, EXP, Likes Count, Bio/Signature, Account Age, and Last Online Timestamp.
- 🏆 **Ranked Details**: Battle Royale (BR) & Clash Squad (CS) points, formatted points, and Max Rank achieved.
- 🏠 **Guild & Clan Stats**: Guild ID, Guild Name, Level, Member Capacity, Leader Name, and Leader Level.
- 🎽 **Equipped Items & Skills**: Avatar ID, Banner ID, Active/Passive Character Skills, Equipped Outfit, Weapon Skins, and Item IDs.
- 📊 **Complete Battle Statistics**: Detailed Solo, Duo, and Squad stats including Matches Played, Wins, Kills, Headshots, Damage, Survival Time, K/D Ratio, and Win Rate %.
- 🚀 **Serverless & Ultra-Fast**: Pre-configured for Vercel deployment with connection pooling for sub-second responses.

---

## 📁 Repository Structure

```
ff-player-info-api-vercel/
├── app.py           # Flask REST API Server & Route Handlers
├── iad_proto.py     # Protobuf Binary Parser, Crypto Engine & Lookup Service
├── requirements.txt # Dependencies (Flask, Flask-CORS, HTTPX, PyCryptodome)
├── vercel.json      # Vercel Serverless Function Configuration
└── README.md        # Comprehensive SEO API Documentation
```

---

## 🚀 Local Installation & Setup

### Prerequisites
- Python 3.9 or higher
- `pip` package manager

```bash
# 1. Clone the repository
git clone https://github.com/memevaiya2O/ff-player-info-api-vercel.git
cd ff-player-info-api-vercel

# 2. Install dependencies
pip install -r requirements.txt

# 3. Start the API server
python3 app.py
```
The server will start locally at `http://localhost:5003`.

---

## ⚡ API Endpoints

### 1. Health Check
```http
GET /
```
**Sample Response:**
```json
{
  "service": "Free Fire OB56 Player Info API (Vercel Ready)",
  "developer": "riad vai",
  "telegram": "https://t.me/TribhujBhai",
  "status": "online",
  "endpoint": "/info?uid={ff_uid}"
}
```

---

### 2. Player Lookup Endpoint
```http
GET /info?uid={ff_uid}
```
*Alternative via HTTP POST:*
```http
POST /info
Content-Type: application/json

{
  "uid": "1704140050"
}
```

---

## 💻 Integration Examples

### cURL
```bash
curl -X GET "https://ff-player-info-api-ob56.vercel.app/info?uid=1704140050"
```

### Python
```python
import requests

url = "https://ff-player-info-api-ob56.vercel.app/info?uid=1704140050"
response = requests.get(url)
data = response.json()

print(f"Player Name: {data['identity']['name']}")
print(f"Level: {data['profile']['level']}")
print(f"Likes: {data['profile']['likes_formatted']}")
```

### JavaScript / Node.js
```javascript
const axios = require('axios');

async function getPlayerInfo(uid) {
  const res = await axios.get(`https://ff-player-info-api-ob56.vercel.app/info?uid=${uid}`);
  console.log(res.data);
}

getPlayerInfo('1704140050');
```

### PHP
```php
<?php
$uid = "1704140050";
$json = file_get_contents("https://ff-player-info-api-ob56.vercel.app/info?uid=" . $uid);
$data = json_decode($json, true);

echo "Player: " . $data['identity']['name'];
?>
```

---

## 📋 Response Schema

| Object | Field | Type | Description |
| :--- | :--- | :--- | :--- |
| `identity` | `uid` | String | Player Unique Identifier |
| `identity` | `name` | String | In-Game Name / Nickname |
| `identity` | `region` | String | Server Region (e.g., `BD`, `IND`, `ME`) |
| `profile` | `level` | Integer | Account Level |
| `profile` | `likes` | Integer | Profile Likes Count |
| `profile` | `account_age` | String | Calculated Account Age (Years & Months) |
| `rank_info` | `br_points` | Integer | Battle Royale Ranked Points |
| `rank_info` | `cs_points` | Integer | Clash Squad Ranked Points |
| `guild` | `guild_name` | String | Guild Name |
| `guild` | `members_formatted` | String | Current Members / Max Capacity |
| `battle_statistics` | `solo`/`duo`/`squad` | Object | Kills, Wins, K/D Ratio, Win Rate % |

---

## 📋 Full Sample JSON Response

```json
{
  "status": "success",
  "developer": "riad vai",
  "identity": {
    "uid": "1704140050",
    "name": "^_^Masud^_^",
    "region": "BD"
  },
  "profile": {
    "level": 58,
    "prime_level": 1,
    "likes": 2545,
    "likes_formatted": "2,545",
    "exp": 732079,
    "exp_formatted": "732,079",
    "bio": "Telegram: @xviberz",
    "created_at": "2019-12-30 11:53 UTC",
    "account_age": "6 years and 11 months",
    "last_login": "45 minutes ago",
    "last_update": "2026-12-18 03:00 UTC"
  },
  "rank_info": {
    "br_points": 3136,
    "br_points_formatted": "3,136",
    "br_max_rank": 306,
    "cs_points": 314,
    "cs_points_formatted": "314",
    "cs_max_rank": 306
  },
  "account": {
    "title_id": 904090026,
    "release": "OB56",
    "season": 54,
    "credit_score": 100,
    "credit_state": "REWARD_STATE_UNCLAIMED",
    "language": "En",
    "gender": "Male"
  },
  "pet": {
    "pet_name": "Falco",
    "pet_level": 4,
    "pet_exp": 540,
    "pet_skin_id": 1310000095
  },
  "guild": {
    "guild_id": "3108525374",
    "guild_name": "ᴅᴀʀᴋɴᴇssㅤメ⟁",
    "guild_level": 1,
    "members_formatted": "20/20",
    "leader": "^_^Masud^_^",
    "leader_level": 58
  },
  "equipment": {
    "avatar_id": 901051015,
    "banner_id": 902051034,
    "equipped_character_id": 102000019,
    "equipped_outfit_id": 1001,
    "equipped_weapon_skin_id": 910031004,
    "skills": [
      102000019,
      5806,
      5306,
      4906,
      2706
    ],
    "all_equipped_item_ids": [
      4,
      1001000103,
      1001,
      904090026,
      306,
      314,
      910031004
    ]
  },
  "pass_and_badges": {
    "booyah_pass_badges": 14
  },
  "battle_statistics": {
    "solo": {
      "matches_played": 545,
      "wins": 24,
      "kills": 1282,
      "headshots": 126,
      "damage_dealt": 1427082,
      "survival_time_seconds": 198337,
      "knockdowns": 521,
      "kd_ratio": 2.46,
      "win_rate_percentage": 4.4
    },
    "duo": {
      "matches_played": 787,
      "wins": 44,
      "kills": 1394,
      "headshots": 186,
      "damage_dealt": 1890139,
      "survival_time_seconds": 299141,
      "knockdowns": 743,
      "kd_ratio": 1.88,
      "win_rate_percentage": 5.59
    },
    "squad": {
      "matches_played": 1066,
      "wins": 71,
      "kills": 942,
      "headshots": 208,
      "damage_dealt": 3687343,
      "survival_time_seconds": 603600,
      "knockdowns": 995,
      "kd_ratio": 0.95,
      "win_rate_percentage": 6.66
    }
  }
}
```

---

## 🌐 Vercel Deployment

This project includes a production-ready `vercel.json` for one-click deployment to Vercel Serverless Functions.

```bash
npm i -g vercel
vercel --prod
```

---

## 👨‍💻 Developer & Support

- **Developer**: [riad vai](https://t.me/TribhujBhai)
- **Telegram Channel / Support**: [https://t.me/TribhujBhai](https://t.me/TribhujBhai)
- **Project Repository**: [ff-player-info-api-vercel](https://github.com/memevaiya2O/ff-player-info-api-vercel)

*Disclaimer: This project is built for educational and research purposes only.*
