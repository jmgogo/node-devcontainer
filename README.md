<p align="center">
  <a href="https://github.com/jmgogo/node-devcontainer">
    <img src="imgs/node.png" alt="Logo">
  </a>
</p>
<h3 align="center">Foreword</h3>
<p align="center">
  A series of node dev container setups to use for your projects.
  <br>
  <a href="https://github.com/jmgogo/node-devcontainer/issues">Report Bug</a>
  ·
  <a href="https://github.com/jmgogo/node-devcontainer/issues">Request Feature</a>
</p>
<br>

## About Node

Node is a runtime for server side JavaScript. It has a very mature ecosystem of packages that can be used to build full stack applications.

## Getting Started

This repository provides development environments for [Node](https://nodejs.org/en) using [Dev Containers](https://containers.dev/). To get started, select the branch that best matches your project requirements.

- **`node`**: setup with node and a volume mount to clone projects into for long term development
- **`node-bind`**: setup with node and a bind mount which is intended for quick prototyping
- **`node-postgres`**: the same setup as the `node` branch with a postgresql database service

Open Docker Desktop to run the Docker daemon, a background process that manages and coordinates Docker containers on your system. On VS Code, start the development container by running `Dev Containers: Rebuild and Reopen In Container` in the command palette. It can be accessed with the keyboard shortcut `ctrl + shift + P` on your keyboard.

## License

This project is licensed under the MIT License.

---

_Checkout the [node docs](https://node.sh/docs) or [devcontainer docs](https://containers.dev/overview) for more information!_