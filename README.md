# Diskover for Lazycat Platform

This project ports [Diskover Community Edition](https://github.com/diskoverdata/diskover-community) to the Lazycat platform, enabling users to deploy and use this powerful open-source file system indexing and search tool with a single click.

## What is Diskover?

Diskover is a file system crawler and disk space usage analyzer that uses Elasticsearch to index and search your file system. It provides powerful analytics and visualization capabilities to help you understand and manage your storage infrastructure.

## Main Features

- **File System Indexing**: Fast and efficient crawling of local and network file systems
- **Advanced Search**: Powerful Elasticsearch-based search capabilities across indexed files and directories
- **Storage Analytics**: Detailed insights into disk space usage, file types, and storage trends
- **Visualization Dashboard**: Interactive charts and graphs for storage analysis
- **Duplicate Detection**: Identify and manage duplicate files across your storage
- **Tag-Based Organization**: Custom tagging system for better file organization
- **Multi-Platform Support**: Works with various file systems and storage backends
- **API Access**: RESTful API for integration with other tools and workflows

## Deployment on Lazycat

This packaging enables seamless deployment of Diskover on the Lazycat platform:

- One-click installation and configuration
- Pre-configured with Elasticsearch backend
- Optimized for cloud and containerized environments
- Easy updates and maintenance through Lazycat platform

## Getting Started

### Prerequisites

- Make
- Git
- lzc-cli (install with `npm install -g @lazycatcloud/lzc-cli`)

### Common Commands

```bash
make help          # Show all available commands
make info          # Display project information
make clean         # Clean build artifacts
make lpk           # Package the application
make deploy        # Deploy to Lazycat platform
make uninstall     # Uninstall from platform
```

## Acknowledgments

This project is built on the shoulders of giants:

- **Diskover Community Team**: For creating and maintaining the excellent open-source file system indexing tool
- **Open Source Community**: For contributions to Diskover and its ecosystem
- **Lazycat Platform**: For providing the infrastructure to easily deploy and manage Diskover instances

## License

This packaging configuration is licensed under the Apache License 2.0.

The Diskover software itself is licensed under the Apache License 2.0 as specified in the [original project repository](https://github.com/diskoverdata/diskover-community).

Copyright (c) 2025 Lazycat Apps

## Related Links

- [Diskover Official Website](https://www.diskoverdata.com/)
- [Diskover Community Repository](https://github.com/diskoverdata/diskover-community)
- [Diskover Documentation](https://docs.diskoverdata.com/)
- [Lazycat Platform](https://lazycat.cloud/)

## Support

For issues related to this Lazycat packaging:
- Open an issue in this repository

For Diskover-specific questions:
- Visit the [Diskover Community Repository](https://github.com/diskoverdata/diskover-community)
- Check the [official documentation](https://docs.diskoverdata.com/)
