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
# manylinux_2_34 does not have 3.15 packages
RUN yum -y update && yum install -y \
  python3.14       \
  python3.14-devel \
  python3.14-pip   \
  python3.14-setuptools

# Force usage of python 3.14
RUN python3.14 -m venv /venv
ENV VIRTUAL_ENV=/venv
ENV PATH=/venv/bin:$PATH

# Install needed python packages
RUN pip install meson mako pyyaml packaging
