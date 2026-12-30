# Mister Download Manager (`v0.5.2`) — Multi-Stream Transfer Suite

**Mister-Download-Manager** (`v0.5.2`) pairs a high-throughput multi-connection HTTP and P2P transfer engine with native **Chrome**, **Firefox**, and **Edge** capture extensions, peer-ratio telemetry, and a **C# (.NET 8)** segment scheduler utility.

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/6cad1762-b9f5-437b-a7c5-cb873dffb6ef" />

<img width="930" height="500" alt="images1" src="https://github.com/user-attachments/assets/4fc3f0ef-070d-4691-82ff-9e0f92ec8010" />
<img width="930" height="500" alt="images2" src="https://github.com/user-attachments/assets/c8f899d0-d477-4af4-b32e-dd36de2e57c3" />

## Segmented HTTP & Browser Capture Pipeline

- **Adaptive Multi-Stream Splitting**: Dynamically splits large archives into 4–32 parallel range requests with automatic SHA-256 verification on reassembly.
- **Native Browser Extensions**: Captures media streams and direct file links from Chromium and Gecko browsers while respecting bandwidth caps and scheduling windows.
- **86-Language Desktop UI**: Clean dark/light queue monitor displaying live peer ratios, disk-write buffers, and per-host concurrency limits.
<img width="546" height="442" alt="images3" src="https://github.com/user-attachments/assets/ff4c78d5-0565-49bd-a353-7c636b0167a7" />

## C# .NET 8 Segment Planner CLI

```bash
dotnet run --project MdmPlanner.csproj -- --size-mb 2048 --streams 16 --cap-mbps 250
```
<img width="1120" height="630" alt="images4" src="https://github.com/user-attachments/assets/ff0d9307-93f1-451c-b752-aca475d59807" />
