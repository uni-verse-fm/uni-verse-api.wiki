# Architecture elements

* S3
  * Profile pictures
  * Tracks
  * Audio samples
  * Plugin Presets

* WebRTC signaling + coturn
  * Instant messaging
  * Synced listening
  * Voice chat? 

* Relational database
  * All of the domain shizz

* RabbitMQ + Fingerprinting server
  * Audio fingerprinting 

* ?Redis? 
  * Caching of fingerprint checking ?



# Hexagonal Architecture

```mermaid
flowchart TD
    A{Domain}
    A -- Database adapter --> B[Postgres]
    C[Gateway API] -- Frontend adapter --> A 
    A -- File storage adapter -->  D[S3]
    E[RabbitMQ] <-- Fingerprinting adapter --> A 
    F[FP] <--> E
    G[WEBRTC] <--Signaling adapter--> A
```

# Database Schema

