# SOC | Water billing and payments

A C# coursework project that connects water billing, customer payments and a retail payment counter. The repository contains four applications.

| Directory | Responsibility |
| --- | --- |
| NWSDB_API | ASP.NET Core API with controllers for customers, meter usage, bills and payments. Uses Entity Framework Core and SQL Server. |
| NWSDBWeb | Web interface for the water-billing system. |
| BankAPI | Bank service used in the card-payment workflow. |
| KellsPos | Retail point-of-sale application for counter payments. |

Start with the controllers in NWSDB_API to trace how the system handles customer accounts, usage and payments. For local development, configure the SQL Server connection and service URLs for your machine before starting the applications.
