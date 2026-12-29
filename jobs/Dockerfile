FROM python:3.15-slim@sha256:0f67aa500f18586fe4e9bb124c4431661e28e5254fddab76027fc8b8fc751b8a

WORKDIR /app

COPY ./jobs/requirements.txt .

RUN pip install --no-cache-dir --only-binary :all: --require-hashes -r requirements.txt && pip check \
	&& pip uninstall -y pip

COPY ./jobs/merge_job.py .

USER 1001:0

CMD ["python", "/app/merge_job.py"]
