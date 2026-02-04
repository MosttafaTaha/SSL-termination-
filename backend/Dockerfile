# Stage 1: Build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy project file
COPY ["Backend.csproj", "./"]

# Restore dependencies
RUN dotnet restore "Backend.csproj"

# Copy the rest of the code
COPY . .

# Build the application
RUN dotnet build "Backend.csproj" -c Release -o /app/build

# Publish the application
RUN dotnet publish "Backend.csproj" -c Release -o /app/publish

# Stage 2: Runtime
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app

# Copy published files from build stage
COPY --from=build /app/publish .

# Expose port
EXPOSE 5231

# Run the application
ENTRYPOINT ["dotnet", "Backend.dll"]
