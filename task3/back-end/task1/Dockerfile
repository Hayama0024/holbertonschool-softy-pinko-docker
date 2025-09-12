FROM ubuntu:latest

RUN apt-get update && apt-get upgrade -y \
 && apt-get install -y python3 python3-pip

# 一部環境で pip 実行時に出る EXTERNALLY-MANAGED 対策（無ければ無視）
RUN rm -f /usr/lib/python*/EXTERNALLY-MANAGED || true

RUN pip3 install flask

WORKDIR /app
COPY ./api.py /app/api.py

EXPOSE 5252
CMD ["python3", "/app/api.py"]
