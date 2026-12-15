FROM python:3.9-slim

# ab (Apache Bench) is in apache2-utils
RUN apt-get update && \
    apt-get install -y --no-install-recommends apache2-utils && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /seed
COPY . .

# creates the posta / postb files at build time
RUN python make-data.py

CMD ["sh", "generate-votes.sh"]
