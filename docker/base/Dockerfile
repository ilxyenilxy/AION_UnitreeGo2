# Base Image
FROM ros:humble-ros-base-jammy

ENV DEBIAN_FRONTEND=noninteractive

# CycloneDDS
RUN apt-get update && apt-get install -y --no-install-recommends \
        git \
        build-essential \
        cmake \
        python3-pip \
    && git clone -b releases/0.10.x https://github.com/eclipse-cyclonedds/cyclonedds.git /opt/cyclonedds-src \
    && cmake -S /opt/cyclonedds-src -B /opt/cyclonedds-src/build \
        -DCMAKE_INSTALL_PREFIX=/opt/cyclonedds \
    && cmake --build /opt/cyclonedds-src/build --target install \
    && rm -rf /opt/cyclonedds-src \
    && git clone https://github.com/unitreerobotics/unitree_sdk2_python.git /opt/unitree/unitree_sdk2_python \
    && cd /opt/unitree/unitree_sdk2_python \
    && CYCLONEDDS_HOME=/opt/cyclonedds pip3 install -e . \
    && rm -rf /var/lib/apt/lists/*

ENV LD_LIBRARY_PATH=/opt/cyclonedds/lib
RUN mkdir -p /ros2_ws/src

# ROS2 bashrc setting
RUN echo "source /opt/ros/humble/setup.bash" >> /root/.bashrc

ENV ROS_DOMAIN_ID=0

CMD ["bash"]