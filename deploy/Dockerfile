# Прод planning-poker: сборка фронта + рантайм (Firestore-эмулятор + статика).
# Сборка из корня репо: docker build -f deploy/Dockerfile -t planning-poker .

# Стадия сборки: Vite запекает VITE_* в бандл на этапе build
FROM node:20-alpine AS build
WORKDIR /app
COPY package.json yarn.lock ./
RUN yarn install --frozen-lockfile
COPY . .
# Эмулятор за внешним Caddy на том же origin: порт 443 + ssl,
# путь /google.firestore.v1.Firestore/* проксируется на :8080 контейнера.
ENV VITE_FB_API_KEY=demo \
    VITE_FB_AUTH_DOMAIN=demo \
    VITE_FB_PROJECT_ID=demo \
    VITE_FB_STORAGE_BUCKET=demo \
    VITE_FB_MESSAGING_SENDER_ID=demo \
    VITE_FB_APP_ID=demo \
    VITE_FB_MEASUREMENT_ID=demo \
    VITE_USE_FIRESTORE_EMULATOR=true \
    VITE_FB_EMULATOR_PORT=443 \
    VITE_FB_EMULATOR_SSL=true
RUN yarn build

# Рантайм: Firestore-эмулятор (standalone jar, без firebase-tools) + статика
FROM node:20-alpine
RUN apk add --no-cache openjdk21-jre-headless
RUN npm install -g serve
WORKDIR /app
COPY --from=build /app/build /app/build
COPY firebase-emulators/cloud-firestore-emulator-v1.19.8.jar /app/firestore-emulator.jar
EXPOSE 3000 8080
CMD ["sh", "-c", "java -jar /app/firestore-emulator.jar --host=0.0.0.0 --port=8080 & npx serve -s build -l 3000"]
