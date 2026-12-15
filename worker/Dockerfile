# ---- build (multistage) ----
FROM --platform=${BUILDPLATFORM} mcr.microsoft.com/dotnet/sdk:8.0 AS build
ARG TARGETPLATFORM
ARG TARGETARCH
ARG BUILDPLATFORM
RUN echo "TARGETPLATFORM=$TARGETPLATFORM TARGETARCH=$TARGETARCH BUILDPLATFORM=$BUILDPLATFORM"

WORKDIR /source
COPY . .
RUN dotnet restore -a $TARGETARCH
RUN dotnet publish -c release -o /app -a $TARGETARCH --self-contained false --no-restore

# ---- run ----
FROM mcr.microsoft.com/dotnet/runtime:8.0
WORKDIR /app
COPY --from=build /app .

# DB settings come from POSTGRES_HOST, POSTGRES_USERNAME, POSTGRES_PASSWORD,
# POSTGRES_DB (defaults: db / postgres / postgres / postgres).
CMD ["dotnet", "Worker.dll"]
