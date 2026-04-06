# 📍 POI Tracker - Core Backend API

The core backend service for the **POI Tracker** application. This RESTful API is built with Java and Spring Boot, designed to handle real-time geolocation tracking, dynamic geofencing, and OpenStreetMap (Overpass API) integration. 

It is engineered with enterprise-level patterns including aggressive data caching, stability algorithms to prevent GPS bounce, and global exception handling.

## ✨ Key Architectural Features

* **🧠 Smart Geofencing Engine:** Calculates real-time distance using the Haversine formula. Includes a `STABILITY_COUNT` algorithm that requires 3 consecutive GPS pings within a 5-meter radius to trigger an entry event, preventing false positives from GPS drift.
* **🛡️ Global Exception Handling:** Utilizes `@RestControllerAdvice` to intercept all system errors (e.g., `ResourceNotFoundException`), preventing stack-trace leaks and guaranteeing predictable, standardized JSON error responses for the frontend.
* **⚡ Dynamic Cache Management:** To prevent rate-limiting from the Overpass API, map data is aggressively cached in memory using `ConcurrentHashMap`. The cache intelligently invalidates only when the user physically moves >111 meters (`0.001` degrees) or 30 seconds have elapsed.
* **Anti-Spam Cooldowns:** Implements a 4-hour notification cooldown per POI per user, evaluated seamlessly via Java Streams against the user's database history.
* **🔒 Stateless Security:** Custom Spring Security configuration utilizing `BCryptPasswordEncoder` to secure user credentials while maintaining open REST pathways for front-end framework integration.

## 🛠️ Tech Stack

* **Framework:** Spring Boot 3 / Java 17
* **Security:** Spring Security (BCrypt)
* **Data Access:** Spring Data JPA / Hibernate
* **Database:** H2 (In-Memory) / MySQL ready
* **External Integration:** OpenStreetMap Overpass API (`RestTemplate`)
* **JSON Processing:** Jackson (`ObjectMapper`)

## 📡 API Endpoints

### Authentication & Users
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/users` | Registers a new user with an encrypted password. |
| `POST` | `/api/users/login` | Authenticates a user and returns session data. |
| `PATCH`| `/api/users/{id}/consent`| Grants background location tracking consent. |

### Location & Tracking
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/location/update` | **Core Engine:** Receives GPS pings, calculates geofences, and triggers notifications. |
| `GET`  | `/api/location/pois` | Returns a cached, distance-sorted list of nearby POIs based on coordinates. |
| `GET`  | `/api/location/history/{id}`| Retrieves a user's historical log of visited places. |

## 🚀 Getting Started

### Prerequisites
* Java 17 or higher
* Maven 3.8+

### Installation & Run

1. **Clone the repository**
   ```bash
   git clone [https://github.com/vanshagyom/POI_BACKEND.git](https://github.com/vanshagyom/POI_BACKEND.git)
   cd tracking-project-backend
