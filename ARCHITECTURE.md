# Spark & Reachy Photo Booth Architecture

## Overview

This repository implements an interactive photo booth system powered by NVIDIA technologies and the Reachy robot. The system uses a microservices architecture with multiple specialized services communicating via Apache Kafka (through Redpanda) for real-time interactions.

## Core Components

### 1. Infrastructure Services
These provide foundational capabilities used by all other services:

- **Redpanda**: Apache Kafka-compatible message broker for service communication
- **MinIO**: Object storage for saving photos, generated images, and other media
- **Phoenix**: Observability platform for tracing and monitoring
- **Grafana LGTM**: Logging, metrics, and tracing visualization

### 2. NVIDIA AI Services (NIMs)
These provide AI capabilities through NVIDIA's inference microservices:

- **Image Generator**: Black Forest Labs FLUX.1-Kontext-dev for AI image generation
- **Riva (Parakeet)**: Speech-to-text conversion for user voice input
- **LLM (TensorRT-LLM)**: GPT-OSS-20b for natural language understanding and response generation

### 3. Application Services
These implement the specific photo booth functionality:

#### Agent Service
- **Role**: Central orchestrator that processes user requests through AI workflows
- **Technology**: NVIDIA Agent Toolkit (NAT)
- **Functions**: 
  - Receives user speech from STT service
  - Processes requests through LLM workflows
  - Coordinates image generation and other AI tools
  - Sends commands to Interaction Manager

#### Interaction Manager Service
- **Role**: Controls the Reachy robot's behavior and coordinates user interactions
- **Functions**:
  - Manages robot state machines (photo booth bot)
  - Processes tool status messages from other services
  - Coordinates robot movements, speech, and animations
  - Handles user detection and tracking events
  - Manages the photo booth interaction flow

#### UI Server Service
- **Role**: Backend for the web interface
- **Functions**:
  - Serves video stream from camera service
  - Manages user session state
  - Broadcasts UI updates via WebSocket
  - Interfaces with MinIO for media storage

#### UI Frontend
- **Role**: Web-based user interface
- **Technology**: React 19, TypeScript, Vite, Tailwind CSS
- **Functions**:
  - Displays robot camera feed
  - Shows captured and generated images
  - Renders speech transcripts
  - Displays system status indicators

#### Camera Service
- **Role**: Provides video stream from the robot's camera
- **Functions**:
  - Captures video from Reachy's camera
  - Streams video to UI services
  - Provides frame capture for photos

#### Robot Controller Service
- **Role**: Low-level control of the Reachy robot hardware
- **Functions**:
  - Executes movement commands
  - Manages robot motors and actuators
  - Provides hardware abstraction layer

#### Speech Services
- **Speech-to-Text Service**: Converts user speech to text (uses Riva NIM)
- **Text-to-Speech Service**: Converts robot responses to speech

#### Tracker Service
- **Role**: Tracks user position and movement
- **Functions**:
  - Processes camera data for user detection
  - Publishes user tracking status
  - Enables robot to follow and center on users

#### Animation Services
- **Animation Database Service**: Stores and manages animation clips
- **Animation Compositor Service**: Creates and plays composite animations for the robot

#### Metrics Service
- **Role**: Collects and reports system metrics
- **Functions**:
  - Gathers performance data from services
  - Exposes metrics for monitoring

#### Remote Control Service
- **Role**: Allows manual control of the system
- **Functions**:
  - Accepts manual commands
  - Can trigger specific interactions or abort sequences

## Communication Flow

1. **User Interaction**:
   - User speaks → Speech-to-Text service converts to text
   - Text sent to Agent Service via Kafka
   - Agent Service processes with LLM workflow
   - Results sent to Interaction Manager via Kafka

2. **Robot Control**:
   - Interaction Manager receives commands
   - Sends movement/speech commands to Robot Controller
   - Manages animation playback via Animation Services
   - Coordinates photo capture with Camera Service

3. **Media Flow**:
   - Photos captured by Camera Service → Stored in MinIO
   - Generated images from Image Generator → Stored in MinIO
   - UI Frontend retrieves media from MinIO via UI Server
   - Video stream from Camera Service → Displayed in UI Frontend

4. **Monitoring**:
   - All services emit traces to Phoenix
   - Metrics collected by Metrics Service
   - Visualized in Grafana LGTM

## Data Flow Example: Photo Booth Interaction

1. User says "Take a picture"
2. Speech-to-Text converts to text → Published to Kafka
3. Agent Service receives text → Processes with LLM
4. Agent Service determines "take_picture" action → Sends command to Kafka
5. Interaction Manager receives command:
   - Directs robot to look at user
   - Triggers photo capture sequence
   - Commands Camera Service to capture image
   - Saves image to MinIO
   - Notifies UI Server of new image
6. UI Server updates session → Notifies UI Frontend
7. UI Frontend displays new photo to user

## Suggested Improvements

1. **Error Handling**: Add more robust error handling and fallback mechanisms
2. **Security**: Implement authentication between services (currently trusting internal network)
3. **Observability**: Add more detailed logging and distributed tracing
4. **Configuration**: Centralize configuration management (currently spread across services)
5. **Documentation**: Add more inline code comments explaining complex logic
6. **Testing**: Implement automated integration tests for service interactions
7. **Performance**: Add caching layers for frequently accessed data
8. **Scalability**: Consider partitioning Kafka topics for better throughput
9. **Health Checks**: Improve service health checks beyond basic HTTP endpoints
10. **Deployment**: Add Kubernetes manifests for easier production deployment

## Technology Choices Rationale

- **Microservices**: Enables independent development and scaling of components
- **Kafka/Redpanda**: Provides reliable, real-time messaging for coordinated actions
- **NVIDIA NIMs**: Optimized AI inference with GPU acceleration
- **React/Vite**: Modern, performant web UI with fast development experience
- **TypeScript**: Catch errors early and improve developer productivity
- **MinIO**: S3-compatible storage that's easy to deploy locally
- **Phoenix/Grafana**: Industry-standard observability stack

## Limitations & Assumptions

- Assumes local deployment on NVIDIA DGX Spark or similar hardware
- Designed for single-user photo booth interactions
- Requires NVIDIA GPU for AI services
- Assumes trusted local network (no service-to-service authentication)
- Optimized for Reachy robot specifically
- Relies on specific hardware configurations (camera, motors, etc.)

## Conclusion

This architecture successfully integrates NVIDIA AI technologies with robotics to create an engaging, interactive photo booth experience. The microservices approach provides flexibility and maintainability, while the use of NVIDIA NIMs ensures high-performance AI capabilities. The system demonstrates how modern AI, robotics, and web technologies can be combined to create immersive user experiences.