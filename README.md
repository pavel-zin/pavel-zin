# Pavel Zinurov

Infrastructure / DevOps student at 42 Paris, specializing in Systems and Networks.

**Available now**, looking for a role in infrastructure, DevOps or a related field.

Website: [pavel-zin.com](https://pavel-zin.com)

[![website status](https://img.shields.io/endpoint?url=https%3A%2F%2Fstatus.pavel-zin.com%2Fapi%2Fv1%2Fendpoints%2Fpublic_main%2Fhealth%2Fbadge.shields&label=website)](https://status.pavel-zin.com)
[![WordPress demo status](https://img.shields.io/endpoint?url=https%3A%2F%2Fstatus.pavel-zin.com%2Fapi%2Fv1%2Fendpoints%2Fpublic_wp-demo%2Fhealth%2Fbadge.shields&label=WordPress%20demo)](https://status.pavel-zin.com)
[![database status](https://img.shields.io/endpoint?url=https%3A%2F%2Fstatus.pavel-zin.com%2Fapi%2Fv1%2Fendpoints%2Finternal_database%2Fhealth%2Fbadge.shields&label=database)](https://status.pavel-zin.com)
[![WireGuard status](https://img.shields.io/endpoint?url=https%3A%2F%2Fstatus.pavel-zin.com%2Fapi%2Fv1%2Fendpoints%2Finternal_internal-network-%28wireguard%29%2Fhealth%2Fbadge.shields&label=WireGuard)](https://status.pavel-zin.com)

I'm interested in designing, building and operating infrastructure, including services, networking and monitoring. I like privacy and free software, and I run a small collection of self-hosted services for myself and a few other users, including file synchronization, a password manager and a reverse proxy.

## Infrastructure and operations

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/pavel-zin/cloud-1"><img src="img/cloud-1.png" width="100%" alt="cloud-1 architecture: Ansible deploys Nginx, WordPress, MariaDB, Redis and Prometheus to an Ubuntu server"></a>
      <br><b><a href="https://github.com/pavel-zin/cloud-1">cloud-1</a></b>: multi-server deployment with Ansible
      <br><br>One playbook takes a fresh Ubuntu server to a working WordPress site, including MariaDB, Redis, Nginx, Let's Encrypt certificates and Prometheus monitoring. Every service has its own Dockerfile.
      <br><br><code>Ansible</code> <code>Docker</code> <code>Nginx</code> <code>MariaDB</code> <code>Redis</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/pavel-zin/infra-platform"><img src="img/infra-platform.png" width="100%" alt="Grafana dashboard with CPU, memory, network and disk usage"></a>
      <br><b><a href="https://github.com/pavel-zin/infra-platform">infra-platform</a></b>: two-node cloud infrastructure
      <br><br>Ansible setup for two Oracle Cloud servers, including a firewall, a WireGuard tunnel, automatic certificates, backups and monitoring. It serves <a href="https://pavel-zin.com">my website</a> and its <a href="https://status.pavel-zin.com">status page</a>.
      <br><br><code>Ansible</code> <code>Docker</code> <code>GitHub Actions</code> <code>Grafana</code> <code>OCI</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/pavel-zin/IoT"><img src="img/inception-of-things.png" width="100%" alt="K3d cluster where Argo CD syncs a deployment from a GitHub repository"></a>
      <br><b><a href="https://github.com/pavel-zin/IoT">Inception-of-Things</a></b>: Kubernetes provisioning and GitOps
      <br><br>Group project. K3s server and agent nodes in Vagrant virtual machines, Ingress routing by hostname, and a K3d cluster where Argo CD syncs the deployment from a Git repository.
      <br><br><code>Kubernetes</code> <code>K3s</code> <code>K3d</code> <code>Argo CD</code> <code>Vagrant</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/pavel-zin/transcendence"><img src="img/transcendence.jpg" width="100%" alt="3D Pong gameplay next to a Kibana dashboard with game statistics"></a>
      <br><b><a href="https://github.com/pavel-zin/transcendence">transcendence</a></b>: real-time multiplayer web application
      <br><br>Group project. 3D Pong with a Fastify backend that manages the game state through WebSockets. I deployed it behind Nginx and added an ELK stack for log collection and analysis.
      <br><br><code>TypeScript</code> <code>Docker</code> <code>Nginx</code> <code>ELK</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/pavel-zin/badass"><img src="img/badass.png" width="100%" alt="GNS3 topology with one spine router, three leaf routers and three hosts"></a>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/pavel-zin/badass">BADASS</a></b>: data center network with BGP EVPN
      <br><br>Group project. The name stands for <i>BGP At Doors of Autonomous Systems is Simple</i>.
      <br><br>Networks built in GNS3 from Docker containers. A VXLAN tunnel joins two hosts, in static and multicast modes. In a small data center, OSPF connects one spine and three leaves, and BGP EVPN shares MAC addresses between the leaves.
      <br><br><code>GNS3</code> <code>BGP EVPN</code> <code>VXLAN</code> <code>OSPF</code> <code>FRRouting</code> <code>Vagrant</code>
    </td>
  </tr>
</table>

## Systems programming in C and C++

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/pavel-zin/minishell"><img src="img/minishell.gif" width="100%" alt="minishell running commands and a pipeline"></a>
      <br><b><a href="https://github.com/pavel-zin/minishell">minishell</a></b>: a small bash-like shell
      <br><br>Group project. Handles pipes, redirections, heredocs, environment variables and signals, with seven builtins.
      <br><br><code>C</code> <code>processes</code> <code>signals</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/pavel-zin/webserv"><img src="img/webserv.png" width="100%" alt="webserv log with incoming requests, a redirect and a CGI script"></a>
      <br><b><a href="https://github.com/pavel-zin/webserv">webserv</a></b>: HTTP server from scratch
      <br><br>Uses non-blocking I/O with a single <code>poll()</code> loop. Configured in the Nginx style, with virtual hosts, CGI, uploads and autoindex.
      <br><br><code>C++98</code> <code>poll</code> <code>CGI</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/pavel-zin/miniRT"><img src="img/minirt.gif" width="100%" alt="Moving through a ray-traced scene"></a>
      <br><b><a href="https://github.com/pavel-zin/miniRT">miniRT</a></b>: ray tracer
      <br><br>Group project. Renders spheres, planes and cylinders with lighting and shadows, and a camera that moves through the scene.
      <br><br><code>C</code> <code>MiniLibX</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/pavel-zin/FdF"><img src="img/fdf.gif" width="100%" alt="Rotating a wireframe mesh"></a>
      <br><b><a href="https://github.com/pavel-zin/FdF">FdF</a></b>: 3D wireframe renderer
      <br><br>Reads a height map and draws it as an isometric wireframe, with rotation, zoom and translation.
      <br><br><code>C</code> <code>MiniLibX</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/pavel-zin/push_swap"><img src="img/push_swap.gif" width="100%" alt="Visualizer replaying a sort"></a>
      <br><b><a href="https://github.com/pavel-zin/push_swap">push_swap</a></b>: sorting with a restricted instruction set
      <br><br>Sorts a stack of integers using only swap, push and rotate operations across two stacks, while keeping the instruction count low.
      <br><br><code>C</code> <code>algorithms</code>
    </td>
    <td width="50%" valign="top">
      <b>More in C and C++</b>
      <br><br><b><a href="https://github.com/pavel-zin/ft_printf">ft_printf</a></b>: printf as a static library, supporting nine conversions with field width, precision and flags.
      <br><br><b><a href="https://github.com/pavel-zin?tab=repositories&q=CPP">C++ 00 to 09</a></b>: ten modules covering memory management, operator overloading, inheritance, exceptions, casts, templates and the STL.
    </td>
  </tr>
</table>

## Python

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/pavel-zin/linear_regression"><img src="img/linear-regression.png" width="100%" alt="Regression line over the car price dataset"></a>
      <br><b><a href="https://github.com/pavel-zin/linear_regression">linear_regression</a></b>
      <br><br>Gradient descent from scratch on a car price dataset.
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/pavel-zin/Python-1"><img src="img/image-processing.jpg" width="100%" alt="Photo with inverted colors"></a>
      <br><b><a href="https://github.com/pavel-zin/Python-1">Image processing</a></b>
      <br><br>Crop, zoom, rotation and color transforms with NumPy.
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/pavel-zin/Python-2"><img src="img/data-visualization.png" width="100%" alt="Income against life expectancy on a log scale"></a>
      <br><b><a href="https://github.com/pavel-zin/Python-2">Data visualization</a></b>
      <br><br>Public datasets loaded with pandas and plotted with matplotlib.
    </td>
  </tr>
</table>

Also [Python-0](https://github.com/pavel-zin/Python-0), [Python-3](https://github.com/pavel-zin/Python-3) and [Python-4](https://github.com/pavel-zin/Python-4), covering packaging, object-oriented code and decorators.
