# Varients include: bookworm, slim, alpine, etc.
ARG VARIANT=trixie
FROM node:${VARIANT}

# Update package registry and install necessary packages
# RUN apt update \
#     && apt install -y --no-install-recommends \

#     # Clean up apt cache and remove unused packages
#     && apt auto-remove -y \
#     && apt clean -y \
#     # Changes default shell to bash for the node user
#     && chsh -s $(which bash) node 

# Prefer to run as non-root user
USER node

# Set working directory to the home directory of the node user
WORKDIR /home/node/workspace

# Default command to keep the container running
CMD ["sleep", "infinity"]