FROM node:22-bookworm-slim AS css
RUN npm install --global --prefix /opt/css rtlcss@2.5.0

FROM debian:trixie
ENV LANG=C.UTF-8

# hadolint ignore=DL3008
RUN export DEBIAN_FRONTEND=noninteractive && \
    apt-get update && \
    apt-get install -y --no-install-recommends ca-certificates curl && \
    platform="$(dpkg --print-architecture)" && \
    curl -fsSL -o /tmp/wkhtmltox.deb \
        "https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.bookworm_${platform}.deb" && \
    curl -fsSL -o /tmp/google-chrome-stable.deb \
        "https://dl.google.com/linux/direct/google-chrome-stable_current_${platform}.deb" && \
    apt-get install -y --no-install-recommends \
        # Development, linting and testing
        /tmp/google-chrome-stable.deb \
        git \
        less \
        procps \
        pylint \
        python-is-python3 \
        python3-venv \
        python3-websocket \
        ripgrep \
        vim \
        # Odoo and add-on dependencies
        nodejs \
        postgresql \
        python3-aiosmtpd \
        python3-asn1crypto \
        python3-astroid \
        python3-babel \
        python3-cbor2 \
        python3-dateutil \
        python3-dbfread \
        python3-decorator \
        python3-docutils \
        python3-feedparser \
        python3-fonttools \
        python3-freezegun \
        python3-geoip2 \
        python3-gevent \
        python3-h11 \
        python3-html2text \
        python3-jinja2 \
        python3-jwt \
        python3-libsass \
        python3-lxml-html-clean \
        python3-mako \
        python3-markdown \
        python3-markdown2 \
        python3-mock \
        python3-munkres \
        python3-num2words \
        python3-ofxparse \
        python3-openid \
        python3-openpyxl \
        python3-openssl \
        python3-paramiko \
        python3-passlib \
        python3-pdfminer \
        python3-phonenumbers \
        python3-pil \
        python3-polib \
        python3-psutil \
        python3-psycogreen \
        python3-psycopg2 \
        python3-pydot \
        python3-pyldap \
        python3-pyparsing \
        python3-pypdf \
        python3-qrcode \
        python3-renderpm \
        python3-reportlab \
        python3-requests \
        python3-rjsmin \
        python3-setproctitle \
        python3-simplejson \
        python3-slugify \
        python3-stdnum \
        python3-suds \
        python3-tz \
        python3-vobject \
        python3-werkzeug \
        python3-xlrd \
        python3-xlsxwriter \
        python3-xlwt \
        python3-xmlsec \
        python3-zeep \
        # Odoo PDF rendering and fonts
        /tmp/wkhtmltox.deb \
        fonts-freefont-ttf \
        fonts-noto-cjk \
        fonts-ocr-b \
        fonts-vlgothic \
        gsfonts && \
    # cleanup
    rm -rf /var/lib/apt/lists/* /tmp/google-chrome-stable.deb /tmp/wkhtmltox.deb \
        /usr/local/include/wkhtmltox /usr/local/lib/libwkhtmltox.so* \
        /usr/share/unicode/*Test.txt /usr/share/unicode/auxiliary/*Test.txt && \
    find /usr/lib/python3* -type f -name '*.pyc' -delete

# hadolint ignore=DL3013
RUN python3 -m venv --system-site-packages /opt/venv && \
    /opt/venv/bin/pip install --no-cache-dir --no-compile \
        # Development, debugging and testing
        debugpy \
        inotify \
        ipython \
        pudb \
        # Odoo add-on dependencies
        ebaysdk \
        firebase-admin==2.17.0 \
        google-api-core==1.34.1 \
        google-auth==2.47.0 \
        google-cloud-firestore==2.23.0 \
        google-cloud-storage==2.14.0 \
        pdf417gen \
        PyPDF2==2.12.1 && \
    find /opt/venv -type f -name '*.pyc' -delete

ENV PATH="/opt/venv/bin:${PATH}"

COPY --from=css /opt/css/ /usr/local/
