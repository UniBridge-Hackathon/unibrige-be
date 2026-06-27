Tôi đang build một hackathon project tên "Grab Comfort" — một accessibility feature cho Grab app giúp người khuyết tật đặt xe bằng giọng nói và được ghép với tài xế có kỹ năng phù hợp.

Setup cho tôi một Node.js + Express backend với cấu trúc sau:

=== FOLDER STRUCTURE ===
backend/
├── src/
│   ├── index.js
│   ├── routes/
│   │   ├── voice.js
│   │   ├── booking.js
│   │   ├── driver.js
│   │   └── rider.js
│   ├── services/
│   │   ├── voiceService.js
│   │   ├── matchingService.js
│   │   └── placesService.js
│   ├── data/
│   │   ├── drivers.json
│   │   ├── riders.json
│   │   └── certifications.json
│   └── middleware/
│       └── errorHandler.js
├── .env.example
└── package.json

=== MOCK DATA ===

drivers.json — 5 tài xế với các certification khác nhau:
- Certifications có thể có: "first_aid", "sign_language", "wheelchair_assist", "visual_assist"
- Mỗi driver có: id, name, phone, rating (4.5-5.0), comfort_trips, certifications[], vehicle{type, plate, has_wheelchair_ramp, has_extra_space}, location{lat, lng gần HCMC}, is_available

riders.json — 1 rider mẫu:
- id: R001, disability_type: "visual", preferences: ["visual_assist", "extra_boarding_time", "silent_ride"]

certifications.json — 4 loại cert với id, label tiếng Việt, icon emoji

=== API ENDPOINTS ===

POST /api/voice/process
- Body: { text: string }
- Gọi Anthropic Claude API (claude-sonnet-4-6) để parse địa điểm từ câu tiếng Việt
- System prompt: extract địa điểm, trả về JSON { raw, candidates[], confidence, needs_clarification, clarification_question }
- Nếu confidence < 0.85 thì needs_clarification = true
- Return: { success, data: { raw, candidates, confidence, needs_clarification, clarification_question } }

POST /api/voice/confirm
- Body: { address: string }
- Mock Google Places — trả về { lat, lng, formatted_address } dựa trên một số địa điểm HCMC hardcode
- Hardcode ít nhất 10 địa điểm nổi tiếng HCMC: Landmark 81, Vincom Quận 7, Bến Thành, Tân Sơn Nhất, v.v.

POST /api/booking/match
- Body: { rider_id, pickup: {lat, lng, address}, dropoff: {lat, lng, address} }
- Load rider từ riders.json theo rider_id
- Chạy matching engine:
  1. Filter: bỏ driver không available, bỏ driver không có wheelchair_ramp nếu rider cần
  2. Score mỗi driver (0-100):
     - Distance: 40% weight (dùng Haversine formula, max 10km)
     - Certification match: 35% weight (% needs của rider được cover)
     - Rating: 15% weight
     - Experience (comfort_trips): 10% weight
  3. Sort descending, pick top 1
  4. Nếu không có ai qua filter → fallback: pick driver available gần nhất, is_fallback: true
- Return: { success, data: { driver, match_score, matched_needs[], eta_minutes, is_fallback } }

GET /api/booking/:id/status
- Mock — return { status: "matched", driver_id: "D001" }

PUT /api/booking/:id/accept
- Update booking status trong memory (không cần persist)
- Return { success: true, message: "Driver accepted" }

PUT /api/booking/:id/decline
- Return { success: true, message: "Finding next driver" }

GET /api/driver/queue
- Return danh sách mock pending requests (2-3 requests mẫu hardcode)
- Mỗi request có: id, rider{name, disability_type, preferences[]}, pickup{address}, dropoff{address}, matched_needs[]

PUT /api/driver/availability
- Body: { driver_id, is_available: boolean }
- Update in memory, return { success: true }

GET /api/rider/:id/profile
- Return rider từ riders.json

PUT /api/rider/:id/preferences
- Body: { preferences: string[] }
- Update in memory, return { success: true }

=== REQUIREMENTS ===
- CORS enabled cho tất cả origins
- Error handling middleware
- Tất cả routes return consistent format: { success: boolean, data: any, error?: string }
- Port mặc định 3001, đọc từ .env
- Dùng @anthropic-ai/sdk cho voice service
- Nodemon cho dev
- .env.example với ANTHROPIC_API_KEY, PORT=3001
- Sau khi tạo xong, chạy npm install và confirm server start được trên port 3001

Tạo đầy đủ tất cả các file, không bỏ sót file nào. Sau khi xong chạy thử để confirm không có lỗi.