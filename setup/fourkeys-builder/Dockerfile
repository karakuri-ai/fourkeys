FROM gcr.io/google.com/cloudsdktool/cloud-sdk:slim@sha256:ee96387b86bf280bb162214ba5a6dbede1c8e612dc3631dabd8ecadeffc1f382

RUN apt-get update && apt-get install -y unzip
RUN curl -fsSLo terraform.zip https://releases.hashicorp.com/terraform/1.0.7/terraform_1.0.7_linux_amd64.zip \
    && echo "bc79e47649e2529049a356f9e60e06b47462bf6743534a10a4c16594f443be7b  terraform.zip" | sha256sum -c - \
    && unzip terraform.zip \
    && rm terraform.zip \
    && mv terraform /usr/bin
