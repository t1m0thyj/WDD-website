# Telegram theme-review bot. The code is fetched from GitHub at build time (only the _src directory),
# so nothing needs to be mounted except a data directory and the .env settings.
#
#   docker build -t wdd-telegram-bot .
#   docker build --build-arg GIT_REF=some-branch-or-tag -t wdd-telegram-bot .
#
# Every build checks GitHub for the latest commit; the cached code is reused only if it hasn't changed.
FROM python:3.14-alpine

# tini runs as PID 1 so the bot shuts down promptly on `docker stop`
RUN apk add --no-cache tini

ARG GITHUB_REPO=t1m0thyj/WDD-website
ARG GIT_REF=main
# Docker re-downloads remote ADD URLs on every build and invalidates the cache when the content changes.
# This response only changes when GIT_REF points to a new commit, so the clone below re-runs exactly then.
ADD https://api.github.com/repos/${GITHUB_REPO}/commits/${GIT_REF} /tmp/latest-commit.json
# Sparse checkout of _src only; git is removed again in the same layer to keep the image small
RUN apk add --no-cache --virtual .git-deps git \
    && git clone --depth 1 --branch "$GIT_REF" --filter=blob:none --sparse "https://github.com/${GITHUB_REPO}.git" /app \
    && git -C /app sparse-checkout set _src \
    && apk del .git-deps

RUN pip install --no-cache-dir --disable-pip-version-check -r /app/_src/requirements.txt

# The bot writes new-themes.csv to its working directory; mount a volume here to persist and access it.
# World-writable so it works with whatever `user:` you run as and with named volumes.
RUN mkdir /data && chmod 777 /data
WORKDIR /data

ENTRYPOINT ["/sbin/tini", "--"]
# -u: unbuffered output so logs show up in `docker logs`; -B: don't write .pyc files
CMD ["python", "-u", "-B", "/app/_src/telegram-bot.py"]
