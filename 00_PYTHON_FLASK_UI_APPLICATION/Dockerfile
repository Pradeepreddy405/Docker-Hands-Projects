
FROM python:3.12-slim

# Python configuration
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# Application working directory
WORKDIR /app

# Copy dependency file first
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Create a non-root user
RUN useradd --create-home appuser

# Copy application files
COPY --chown=appuser:appuser . .

# Run application as non-root user
USER appuser

# Application port
EXPOSE 8000

# Start Flask application using Gunicorn
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
