# Backstage Spring Batch Dashboard Plugin

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

A Backstage plugin for monitoring and managing Spring Batch jobs with comprehensive execution tracking, failure analysis, and step-level metrics visualization.

## Features

- **Multi-Environment Support**: Monitor Spring Batch jobs across multiple environments (dev, qa, production)
- **Job Execution Tracking**: View detailed execution history with status, duration, and parameters
- **Failure Analysis**: Dedicated view for analyzing failed jobs with error messages and patterns
- **Step-Level Metrics**: Deep dive into individual step executions with read/write/skip counts
- **Retry History**: Track job retry attempts and their outcomes
- **Boot Version Support**: Works with both Spring Boot 3.x (Spring Batch 5.x) and Spring Boot 4.x (Spring Batch 6.x)
- **Real-Time Filtering**: Filter executions by status, job name, and boot version
- **Date Range Selection**: Analyze jobs within specific time periods
- **Performance Metrics**: Track execution duration and identify slow jobs
- **PostgreSQL Storage**: Direct connection to Spring Batch metadata tables

## Screenshots

### Dashboard Overview
![Dashboard Overview](.github/images/spring-batch-dashboard-overview.png)

### Job Executions
![Job Executions](.github/images/spring-batch-dashboard-excutions.png)

### Execution Detail
![Execution Detail](.github/images/spring-batch-dashboard-execution-detail.png)

### Job Instances
![Job Instances](.github/images/spring-batch-dashboard-instances.png)

### Failure Analysis
![Failure Analysis](.github/images/spring-batch-dashboard-failures.png)

## Installation

### 1. Install the plugins

```bash
# From your Backstage root directory
yarn add --cwd packages/app @jikwan/backstage-plugin-spring-batch-dashboard
yarn add --cwd packages/backend @jikwan/backstage-plugin-spring-batch-dashboard-backend
```

### 2. Add the frontend plugin

Add a new route to your Backstage app:

```typescript
// packages/app/src/App.tsx
import { SpringBatchPage } from '@jikwan/backstage-plugin-spring-batch-dashboard';

const routes = (
  <FlatRoutes>
    {/* ... other routes ... */}
    <Route path="/spring-batch-dashboard" element={<SpringBatchPage />} />
  </FlatRoutes>
);
```

Add a sidebar menu item:

```typescript
// packages/app/src/components/Root/Root.tsx
import TimelineIcon from '@mui/icons-material/Timeline';

export const Root = ({ children }: PropsWithChildren<{}>) => (
  <SidebarPage>
    <Sidebar>
      {/* ... other items ... */}
      <SidebarItem icon={TimelineIcon} to="spring-batch-dashboard" text="Spring Batch Dashboard" />
    </Sidebar>
    {children}
  </SidebarPage>
);
```

### 3. Add the backend plugin

```typescript
// packages/backend/src/index.ts
import { createBackend } from '@backstage/backend-defaults';

const backend = createBackend();

// ... other plugins ...

backend.add(import('@jikwan/backstage-plugin-spring-batch-dashboard-backend'));

backend.start();
```

### 4. Configure the plugin

Add the following to your `app-config.yaml`:

```yaml
springBatch:
  # Default environment (optional, defaults to first environment if not set)
  defaultEnvironment: dev

  # Multi-environment database configurations
  databases:
    # Development environment
    dev:
      client: pg
      connection:
        host: ${DEV_SPRING_BATCH_DB_HOST}
        port: 5432
        user: ${DEV_SPRING_BATCH_DB_USER}
        password: ${DEV_SPRING_BATCH_DB_PASSWORD}
        database: spring_batch
      pool:
        min: 2
        max: 10

    # QA environment
    qa:
      client: pg
      connection:
        host: ${QA_SPRING_BATCH_DB_HOST}
        port: 5432
        user: ${QA_SPRING_BATCH_DB_USER}
        password: ${QA_SPRING_BATCH_DB_PASSWORD}
        database: spring_batch
      pool:
        min: 2
        max: 10

    # Production environment
    production:
      client: pg
      connection:
        host: ${PRD_SPRING_BATCH_DB_HOST}
        port: 5432
        user: ${PRD_SPRING_BATCH_DB_USER}
        password: ${PRD_SPRING_BATCH_DB_PASSWORD}
        database: spring_batch
      pool:
        min: 5
        max: 20
```

### 5. Set up environment variables

Create a `.env` file in your Backstage root directory:

```bash
# Development Spring Batch Database
DEV_SPRING_BATCH_DB_HOST=localhost
DEV_SPRING_BATCH_DB_USER=postgres
DEV_SPRING_BATCH_DB_PASSWORD=postgres

# QA Spring Batch Database
QA_SPRING_BATCH_DB_HOST=qa-db.example.com
QA_SPRING_BATCH_DB_USER=spring_batch_user
QA_SPRING_BATCH_DB_PASSWORD=secure_password

# Production Spring Batch Database
PRD_SPRING_BATCH_DB_HOST=prd-db.example.com
PRD_SPRING_BATCH_DB_USER=spring_batch_user
PRD_SPRING_BATCH_DB_PASSWORD=secure_password
```

### 6. Database Setup

The plugin requires Spring Batch metadata tables with specific naming conventions:

- **Spring Boot 3.x (Spring Batch 5.x)**: Tables prefixed with `boot3_` (e.g., `boot3_batch_job_execution`)
- **Spring Boot 4.x (Spring Batch 6.x)**: Tables prefixed with `boot4_` (e.g., `boot4_batch_job_execution`)

See `plugins/spring-batch-backend/database/schema.sql` for the complete schema.

## Requirements

- **Backstage**: >= 1.0.0
- **PostgreSQL**: Database for Spring Batch metadata
- **Spring Batch**: 5.x (Spring Boot 3.x) or 6.x (Spring Boot 4.x)
- **Node.js**: >= 18.x

## How It Works

1. **Database Connection**: Plugin connects directly to your Spring Batch metadata database(s)
2. **Data Reading**: Queries Spring Batch tables (`BATCH_JOB_EXECUTION`, `BATCH_STEP_EXECUTION`, etc.)
3. **Multi-Version Support**: Automatically detects and queries the correct table prefix based on boot version
4. **Environment Switching**: Users can switch between environments using the dropdown selector
5. **Real-Time Data**: All data is fetched in real-time from the database (no caching)

## Available Pages

- **Dashboard**: Overview of recent executions with filtering and statistics
- **Execution Detail**: Detailed view of a specific job execution with all parameters and steps
- **Step Detail**: In-depth metrics for individual step executions
- **Retry History**: View all retry attempts for a specific job instance
- **Failures**: Dedicated page for analyzing failed jobs

## API Endpoints

The backend plugin provides the following REST API endpoints:

- `GET /api/spring-batch-dashboard/environments` - Get available environments
- `GET /api/spring-batch-dashboard/executions` - List job executions with filtering
- `GET /api/spring-batch-dashboard/executions/:id` - Get execution details
- `GET /api/spring-batch-dashboard/instances/:id/executions` - Get executions for a job instance
- `GET /api/spring-batch-dashboard/steps/:id` - Get step execution details
- `GET /api/spring-batch-dashboard/jobs` - List all jobs
- `GET /api/spring-batch-dashboard/jobs/:name` - Get job details

Query parameters:
- `environment` - Target environment (required for most endpoints)
- `bootVersion` - Spring Boot version (`Boot3` or `Boot4`)
- `status` - Filter by execution status (`COMPLETED`, `FAILED`, `STARTED`, etc.)
- `jobName` - Filter by job name
- `from` - Start date (ISO 8601)
- `to` - End date (ISO 8601)
- `limit` - Maximum number of results
- `offset` - Pagination offset

## Development

### Build

```bash
yarn install
yarn build
```

### Test

```bash
yarn test
```

### Lint

```bash
yarn lint
```

## Configuration Options

### Environment Configuration

You can configure as many environments as needed. Each environment requires its own database connection:

```yaml
springBatch:
  databases:
    dev:
      # ... config ...
    staging:
      # ... config ...
    prod-us:
      # ... config ...
    prod-eu:
      # ... config ...
```

### Default Environment

Set the default environment that will be selected when users first open the plugin:

```yaml
springBatch:
  defaultEnvironment: production
```

If not specified, the first environment in the list will be used as default.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the Apache-2.0 License - see the [LICENSE](LICENSE) file for details.

## Support

- [Report a bug](https://github.com/zc149/backstage-plugin-spring-batch-dashboard/issues)
- [Request a feature](https://github.com/zc149/backstage-plugin-spring-batch-dashboard/issues)
- [Documentation](https://github.com/zc149/backstage-plugin-spring-batch-dashboard/blob/main/README.md)

## Acknowledgments

- Built for [Backstage](https://backstage.io/)
- Designed for [Spring Batch](https://spring.io/projects/spring-batch)
