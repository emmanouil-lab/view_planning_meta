FROM nvidia/cuda:11.4.3-cudnn8-runtime-ubuntu20.04

ENV DEBIAN_FRONTEND=noninteractive
ENV LANG=en_US.UTF-8
ENV LC_ALL=en_US.UTF-8

# ========= Base tools =========
RUN apt-get update || true && apt-get install -y --no-install-recommends \
    ca-certificates curl gnupg2 lsb-release locales git zsh sudo \
 && locale-gen en_US.UTF-8 \
 && update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8 \
 && rm -rf /var/lib/apt/lists/*

# ========= Create non-root user =========
ARG USERNAME=emmanouil
ARG USER_UID=1000
ARG USER_GID=${USER_UID}

RUN groupadd --gid ${USER_GID} ${USERNAME} \
 && useradd -m -s /bin/zsh --uid ${USER_UID} --gid ${USER_GID} ${USERNAME} \
 # ensure groups exist (idempotent)
 && (getent group video  >/dev/null || groupadd -r video) \
 && (getent group render >/dev/null || groupadd -r render) \
 # now you can add the user to them
 && usermod -aG sudo,video,render ${USERNAME} \
 && echo "${USERNAME} ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/${USERNAME} \
 && chmod 0440 /etc/sudoers.d/${USERNAME}


# ========= ROS key & repo =========
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl gnupg2 lsb-release \
 && curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | apt-key add - \
 && echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list \
 && rm -rf /var/lib/apt/lists/*

# ========= ROS Noetic core =========
RUN apt-get update && apt-get install -y --no-install-recommends \
    ros-noetic-desktop-full \
    python3-catkin-tools python3-rosdep python3-vcstool \
    build-essential \
 && rosdep init || true \
 && rosdep update || true \
 && rm -rf /var/lib/apt/lists/*

# ========= ROS extras =========
RUN apt-get update && apt-get install -y --no-install-recommends \
    ros-noetic-perception \
    ros-noetic-gazebo-ros \
    ros-noetic-octomap-ros \
    ros-noetic-octomap-msgs \
    ros-noetic-octomap-rviz-plugins\
    ros-noetic-controller-manager \
    ros-noetic-urdf \
    ros-noetic-rospy-message-converter\
    ros-noetic-tf-conversions \
    ros-noetic-joint-state-controller \
    ros-noetic-diagnostic-updater \
    ros-noetic-depth-image-proc\
    ros-noetic-robot-state-publisher \
    ros-noetic-realsense2-camera \
    ros-noetic-realsense2-description\
    ros-noetic-ddynamic-reconfigure \
    ros-noetic-rtabmap-ros \
    ros-noetic-imu-filter-madgwick \
    ros-noetic-gazebo-plugins \
    ros-noetic-gazebo-ros-pkgs \
    ros-noetic-gazebo-ros-control \
    ros-noetic-teleop-twist-keyboard\
    ros-noetic-xacro \
    ros-noetic-mavros\
    ros-noetic-mavros-extras\
    ros-noetic-mavros-msgs\

 && rm -rf /var/lib/apt/lists/*

# ========= Extra deps =========
RUN set -eux; apt-get update && apt-get install -y --no-install-recommends \
    libglew-dev cmake libeigen3-dev \
    ninja-build \
  exiftool \
  zip \
  unzip \
  python3-empy \
  python3-dev \
  python3-pip \
  python3-numpy \
  python3-toml \
  python3-yaml \
  python3-jinja2 \
  libtinyxml2-dev \
  clang\
    libboost-dev libboost-thread-dev libboost-filesystem-dev \
    libpng-dev libjpeg-dev libtiff-dev libopenexr-dev \
    libxi-dev libxxf86vm-dev libxrandr-dev libxcursor-dev \
    libgl1-mesa-dev libglu1-mesa-dev libegl1-mesa-dev \
    libpython3-dev libepoxy-dev python3-pip python3-tk python3-lib2to3 \
    python-is-python3 \
 && rm -rf /var/lib/apt/lists/*


 RUN apt-get update && apt-get install -y \
    gazebo11 \
    libgazebo11-dev \
    protobuf-compiler \
    libprotobuf-dev \
    libprotoc-dev \
    libeigen3-dev \
    libxml2-dev \
    libxslt1-dev \
    libignition-math6-dev || apt-get install -y libignition-math-dev && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Αν χρειάζεσαι ROS Gazebo integration
RUN apt-get update && apt-get install -y \
    ros-noetic-gazebo-ros-pkgs \
    ros-noetic-gazebo-ros-control && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Python deps για PX4
RUN python3 -m pip install --no-cache-dir \
    kconfiglib \
    jsonschema \
    lxml



# ========= Python tools =========
RUN python3 -m pip install --no-cache-dir --upgrade pip \
 && python3 -m pip install --no-cache-dir --upgrade evo --no-binary evo

# ========= Pangolin deps =========
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential cmake git ca-certificates \
    libeigen3-dev libglew-dev \
    libgl1-mesa-dev libegl1-mesa-dev \
    libjpeg-dev libpng-dev \
    libavcodec-dev libavformat-dev libavutil-dev libswscale-dev \
    libdc1394-22-dev \
 && rm -rf /var/lib/apt/lists/*

# ========= Build Pangolin =========
ARG PANGOLIN_REF=master
WORKDIR /View_planning_ws
RUN git clone --depth=1 --branch "${PANGOLIN_REF}" https://github.com/stevenlovegrove/Pangolin.git

RUN set -eux; \
  cd /View_planning_ws/Pangolin && \
  grep -RIl -- '-Wno-deprecated-register\|-Wno-null-pointer-subtraction\|-Wno-null-pointer-arithmetic' . | \
    xargs -r sed -i -e 's/-Wno-deprecated-register//g' \
                    -e 's/-Wno-null-pointer-subtraction//g' \
                    -e 's/-Wno-null-pointer-arithmetic//g' && \
  rm -rf build && mkdir build && cd build && \
  cmake .. -DCMAKE_BUILD_TYPE=Release \
           -DCMAKE_CXX_FLAGS="-Wno-error -Wno-deprecated-copy" \
           -DBUILD_PANGOLIN_PYTHON=OFF \
           -DBUILD_EXAMPLES=OFF \
           -DPANGOLIN_ENABLE_OPENEXR=OFF && \
  make -j"$(nproc)" && make install && ldconfig

ENV CMAKE_PREFIX_PATH=/usr/local:$CMAKE_PREFIX_PATH

# ========= Switch default user & shell =========
USER ${USERNAME}
SHELL ["/bin/zsh", "-c"]

