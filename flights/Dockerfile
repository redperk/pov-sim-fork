# Use the official Python 3.8 image as the base image
FROM python:3.8-slim-buster

# Set the working directory inside the container
WORKDIR /python-docker

# Copy the requirements file into the container
COPY requirements.txt requirements.txt

# Install the required dependencies
RUN pip3 install -r requirements.txt

# Auto-detect installed libraries and install their OTel instrumentations
# This finds Flask and installs opentelemetry-instrumentation-flask automatically
RUN opentelemetry-bootstrap -a install

# Copy the rest of your application code into the container
COPY . .

# Expose port 5001
EXPOSE 5001

# Run Flask wrapped with opentelemetry-instrument for auto-instrumentation
CMD ["opentelemetry-instrument", "python3", "-m", "flask", "run", "--host=0.0.0.0", "--port=5001"]
