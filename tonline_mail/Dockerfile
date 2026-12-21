FROM python:3.13-slim
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
RUN pip install --no-cache-dir mcp==2.4.0 imapclient==4.3.0 pypdf==7.4.2 uvicorn==0.58.0 starlette==1.11.2 python-multipart==0.0.37
COPY server.py /server.py
CMD ["python", "/server.py"]
