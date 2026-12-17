FROM node:22-bookworm-slim AS css
RUN npm install --global --prefix /opt/css rtlcss@2.4.0 less@2 less-plugin-clean-css@1

FROM ubuntu:18.04
ENV LANG=C.UTF-8

# hadolint ignore=DL3008,DL3013
RUN export DEBIAN_FRONTEND=noninteractive && \
    apt-get update && \
    apt-get install -y --no-install-recommends ca-certificates curl && \
    platform="$(dpkg --print-architecture)" && \
    curl -fsSL -o /tmp/wkhtmltox.deb \
        "https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6-1/wkhtmltox_0.12.6-1.bionic_${platform}.deb" && \
    apt-get install -y --no-install-recommends \
        # Build dependencies
        build-essential \
        libjpeg8-dev \
        python-dev \
        python-pip \
        python-setuptools \
        python3-dev \
        python3-pip \
        zlib1g-dev \
        # Development, linting and testing
        chromium-browser \
        git \
        ipython \
        ipython3 \
        less \
        procps \
        python-pudb \
        python3-pudb \
        python3-websocket \
        vim \
        # Odoo and add-on dependencies
        nodejs \
        postgresql \
        python-babel \
        python-dateutil \
        python-decorator \
        python-docutils \
        python-feedparser \
        python-gdata \
        python-geoip2 \
        python-gevent \
        python-html2text \
        python-jinja2 \
        python-ldap \
        python-libxslt1 \
        python-lxml \
        python-mako \
        python-markdown \
        python-matplotlib \
        python-mock \
        python-ofxparse \
        python-openid \
        python-passlib \
        python-phonenumbers \
        python-psutil \
        python-psycogreen \
        python-psycopg2 \
        python-pychart \
        python-pydot \
        python-pyldap \
        python-pyparsing \
        python-pypdf2 \
        python-reportlab \
        python-requests \
        python-setproctitle \
        python-simplejson \
        python-slugify \
        python-sphinx-patchqueue \
        python-tz \
        python-unittest2 \
        python-vatnumber \
        python-vobject \
        python-webdav \
        python-werkzeug \
        python-xlrd \
        python-xlsxwriter \
        python-xlwt \
        python-yaml \
        python-zsi \
        python3-babel \
        python3-dateutil \
        python3-dbfread \
        python3-decorator \
        python3-docutils \
        python3-feedparser \
        python3-fonttools \
        python3-geoip2 \
        python3-gevent \
        python3-html2text \
        python3-jinja2 \
        python3-libsass \
        python3-lxml \
        python3-mako \
        python3-markdown \
        python3-mock \
        python3-ofxparse \
        python3-openid \
        python3-openssl \
        python3-passlib \
        python3-phonenumbers \
        python3-pil \
        python3-polib \
        python3-psutil \
        python3-psycopg2 \
        python3-pydot \
        python3-pyldap \
        python3-pyparsing \
        python3-pypdf2 \
        python3-reportlab \
        python3-requests \
        python3-setproctitle \
        python3-simplejson \
        python3-slugify \
        python3-tz \
        python3-vatnumber \
        python3-vobject \
        python3-werkzeug \
        python3-xlrd \
        python3-xlsxwriter \
        python3-yaml \
        # Odoo PDF rendering and fonts
        /tmp/wkhtmltox.deb \
        fonts-freefont-ttf \
        fonts-khmeros-core \
        fonts-noto-cjk \
        fonts-ocr-b \
        fonts-vlgothic && \
    python2 -m pip install --no-cache-dir --upgrade "pip<21" "setuptools<45" && \
    python2 -m pip install --no-cache-dir --no-compile \
        # Development, debugging and testing
        debugpy \
        # Odoo and add-on dependencies
        ebaysdk==2.1.4 \
        Pillow==3.4.1 \
        pyPdf==1.13 \
        suds-jurko==0.6 && \
    python3 -m pip install --no-cache-dir --upgrade "pip<22" "setuptools<58" && \
    python3 -m pip install --no-cache-dir --no-compile \
        # Development, debugging and testing
        debugpy \
        # Odoo and add-on dependencies
        ebaysdk==2.1.5 \
        firebase-admin==2.17.0 \
        google-api-core==1.32.0 \
        google-auth==1.35.0 \
        google-cloud-firestore==2.5.3 \
        google-cloud-storage==2.0.0 \
        num2words==0.5.10 \
        suds-jurko==0.6 \
        xlwt==1.3.* \
        zeep==3.2.0 && \
    apt-get purge -y --auto-remove build-essential libjpeg8-dev python-dev python3-dev zlib1g-dev && \
    # cleanup
    rm -rf /var/lib/apt/lists/* /tmp/wkhtmltox.deb \
        /usr/local/include/wkhtmltox /usr/local/lib/libwkhtmltox.so* && \
    find /usr/lib/python3* -type f -name '*.pyc' -delete

COPY --from=css /opt/css/ /usr/local/
