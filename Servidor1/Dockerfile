FROM python:latest

COPY app2.py .
COPY templates ./templates

EXPOSE 5000

RUN pip install flask
RUN pip install mysql-connector-python

CMD ["python", "app2.py"]