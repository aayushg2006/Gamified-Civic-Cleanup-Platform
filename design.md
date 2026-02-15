# Gamified Civic Cleanup Platform – System Design

## 1. Design Principles

- Mobile-first architecture
- AI-based trust and verification
- Event-driven, serverless backend
- Human-in-the-loop validation
- NGO and government readiness

---

## 2. High-Level Architecture Diagram

```

+-------------------------------------------------------------+

| React Native / Expo Mobile App                                  |
| --------------------------------------------------------------- |
| • Before Cleanup Video Capture                                  |
| • After Cleanup Photo (Ghost Overlay Camera)                    |
| • GPS + Timestamp Lock                                          |
| • Map, Leaderboard, Rewards UI                                  |
| +---------------------------+---------------------------------+ |

```
                        |
                        | HTTPS + JWT
                        v
```

+---------------------------+---------------------------------+
|                   Amazon API Gateway                         |
+---------------------------+---------------------------------+
|
v
+---------------------------+---------------------------------+
|                   Amazon Cognito                              |
|            (OTP Authentication + Roles)                      |
+---------------------------+---------------------------------+
|
v
+-------------------------------------------------------------+

| Backend Services (AWS Lambda)                                   |
| --------------------------------------------------------------- |
| • Cleanup Submission Service                                    |
| • AI Verification Orchestrator                                  |
| • Points & Rewards Engine                                       |
| • Map / Zone Status Service                                     |
| • Notification Service                                          |
| +---------------------------+-------------------+-------------+ |

```
        |                                   |
        | Media Upload                      | Metadata
        v                                   v
```

+---------------------------+      +--------------------------+
|        Amazon S3           |      |      Amazon DynamoDB     |
|----------------------------|      |--------------------------|
| • Before Videos            |      | • Users                  |
| • After Images             |      | • Cleanups               |
| • AI Results               |      | • Leaderboards           |
| • Audit Proof              |      | • Peer Reviews           |
+-------------+--------------+      +------------+-------------+
|
| S3 Event Trigger
v
+---------------------------+
| AI Orchestrator (Lambda)  |
+-------------+-------------+
|
v
+---------------------------+
| YOLOv8 Inference Service  |
| (EC2 GPU / SageMaker)     |
+-------------+-------------+
|
v
+---------------------------+
| Verification Decision     |
| + Community Review Logic  |
+-------------+-------------+
|
v
+---------------------------+
| Rewards, Map Update &     |
| Notifications (SNS)       |
+---------------------------+

````

---

## 3. Client Layer Design

### Mobile Application
- Built using React Native / Expo
- Ghost overlay camera ensures image alignment
- Offline media capture with delayed upload
- Displays maps, leaderboards, and rewards

---

## 4. Backend API Design

### Cleanup Submission Endpoint

```http
POST /cleanup/submit
Authorization: Bearer <JWT>
Content-Type: application/json
````

```json
{
  "beforeVideoUrl": "s3://before-videos/cleanup123.mp4",
  "afterImageUrl": "s3://after-images/cleanup123.jpg",
  "latitude": 19.0760,
  "longitude": 72.8777,
  "timestamp": "2026-02-14T10:30:00Z"
}
```

---

## 5. Event-Driven AI Pipeline

### S3 Triggered Lambda

```js
exports.handler = async (event) => {
  const record = event.Records[0];
  const objectKey = record.s3.object.key;

  await invokeYOLOv8Inference(objectKey);
};
```

---

## 6. AI / ML Design (YOLOv8)

### Model Capabilities

* Trash object detection
* Instance segmentation
* Cleanup type classification

### AI Output Format

```json
{
  "trash_area_before": 1500,
  "trash_area_after": 200,
  "cleaned_area_percent": 86.7,
  "cleanup_type": "road_litter",
  "confidence": 0.94
}
```

---

## 7. Verification & Scoring Logic

### Area Cleaned Calculation

```python
cleaned_percentage = (
    (area_before - area_after) / area_before
) * 100
```

### Decision Logic

```python
if cleaned_percentage >= 70 and confidence >= 0.85:
    status = "AUTO_VERIFIED"
elif cleaned_percentage >= 40:
    status = "COMMUNITY_REVIEW"
else:
    status = "REJECTED"
```

---

## 8. Human-in-the-Loop Verification

* Triggered for low-confidence AI results
* Nearby users vote on cleanup authenticity
* Final decision combines AI and community input

---

## 9. Map & Zone Management

* Zones stored as geo-coordinates
* States:

  * Red → Dirty
  * Green → Cleaned
* Green zones expire after a fixed duration

---

## 10. Notifications

* Amazon SNS used for:

  * Cleanup verification
  * Reward updates
  * Rank changes
  * Challenges

---

## 11. Analytics & Reporting

* NGO and government dashboards provide:

  * Verified cleanup statistics
  * Area cleaned per ward
  * Volunteer participation
  * AI verification accuracy

---

## 12. Security & Abuse Prevention

* Signed S3 upload URLs
* GPS and timestamp validation
* AI-based fraud detection
* Immutable audit records

---

## 13. Scalability & Future Enhancements

* Regional language support
* CSR-sponsored challenges
* Predictive litter hotspot analysis
* Municipal system integrations

---

## 14. Conclusion

This design delivers a scalable, secure, and AI-driven civic engagement platform that transforms cleanliness into a verified, rewarding, and community-powered activity.

