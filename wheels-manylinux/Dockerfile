FROM quay.io/pypa/manylinux_2_34_x86_64

# Install dockerfile dependency
RUN yum -y update && yum install -y \
  cmake                \
  flex                 \
  git-lfs              \
  mesa-dri-drivers     \
  mesa-libEGL-devel    \
  perl                 \
  xorg-x11-server-Xvfb

# Install superbuild dependencies
RUN yum -y update && yum install -y \
  python3.13       \
  python3.13-devel \
  python3.13-pip   \
  python3.13-setuptools

# Force usage of python 3.13
RUN python3.13 -m venv /venv
ENV VIRTUAL_ENV=/venv
ENV PATH=/venv/bin:$PATH

# Install needed python packages
RUN pip install meson mako pyyaml packaging
