# MicroServicesDeployment
<img width="1542" height="644" alt="Screenshot 2026-12-07 155827" src="https://github.com/user-attachments/assets/ec8bfff8-f055-4f2a-aaa8-c07b171c083a" />
<img width="1106" height="266" alt="Screenshot 2026-12-07 155834" src="https://github.com/user-attachments/assets/cf331e43-af5c-4f71-bef3-bc3fd6f0d050" />
<img width="1752" height="970" alt="Screenshot 2026-12-07 160109" src="https://github.com/user-attachments/assets/fb11b8d8-b450-4e89-879d-bf84ce32b942" />
<img width="1799" height="947" alt="Screenshot 2026-12-07 160117" src="https://github.com/user-attachments/assets/0a83469b-88e4-42dd-b263-83a361b5de6f" />
1. Docker only packages existing files into an image rather than building Java projects itself, so Maven runs first to compile the source code, run tests, and create the .jar file that COPY puts into the container.
2. The CI pipeline compiles the code and packages it with a Java runtime into a self-contained image pushed to ghcr.io, allowing Docker Compose to pull and run it directly without source code or build tools.
3. Inside the order container, localhost refers only to itself, whereas Docker Compose provides built-in DNS on a shared network so order can reach catalog by service name (http://catalog:8081)
