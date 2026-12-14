=======
MongoDB
=======

- `MongoDB Community Server <https://www.mongodb.com/try/download/community>`_
- **npm** i *@pi-r/mongodb*

.. tip:: *Atlas* installations can also use the ``mongodb`` source format.

Interface
=========

.. code-block:: typescript

  import type * as "m" from "mongodb";

  interface MongoDBDataSource extends DbDataSource {
      source: "mongodb";
      table: string;

      uri: string; // Connection string
      /* OR */
      credential: string | MongoDBCredential;

      id?: string; // Uses ObjectId
      query?: m.Filter<m.Document>;
      query?: { value: m.Filter<m.Document>, options?: m.CommandOperationOptions };
      withFields?: m.Document; // FindCursor.project

      aggregate?: m.Document[] | { pipeline: m.Document[], options: m.AggregateOptions };
      distinct?: keyof m.WithId<m.Document> | [keyof m.WithId<m.Document>, Filter<m.Document>?, m.DistinctOptions?];

      command?: m.Document | m.Document[]; // Calls m.runCommand before any queries
      bulkWrite?: m.ClientBulkWriteModel[]; // Calls m.bulkWrite before any queries

      update?: m.UpdateFilter<m.Document> | m.OptionalUnlessRequiredId<unknown>[];
      updateType?: 0 | 1 | 2 | 3; // 0 - update | 1 - insert | 2 - replace | 3 - delete

      options?: m.MongoClientOptions | m.UpdateFilter<m.Document> | m.OptionalUnlessRequiredId<unknown>[];
      client?: {
          db?: m.DbOptions; // Used with "name"
          collection?: m.CollectionOptions; // Used with "table"
          command?: m.RunCommandOptions; // Used with "command"
          bulkWrite?: m.ClientBulkWriteOptions; // Used with "bulkWrite"
      };
      execute?: {
          insert?: m.BulkWriteOptions; // Used with "update - insert"
          update?: m.UpdateOptions; // Used with "update"
      };

      sort?: string | m.Sort | { value: m.Sort, direction: m.SortDirection };
      timeoutMS?: number; // Overrides MongoClient.timeoutMS

      driverInfo?: m.DriverInfo; // appendMetadata
  }

  interface MongoDBCredential extends ServerAuth, m.MongoClientOptions {/* Empty */}

Pool
----

.. code-block:: typescript

  import type { MongoClientOptions } from "mongodb";

  interface PoolConfig {
      min?: number; // minPoolSize
      max?: number; // maxPoolSize
      idle?: number; // maxIdleTimeMS
      queue_max?: number; // maxConnecting
      queue_idle?: number; // waitQueueTimeoutMS
      timeout?: number; // connectTimeoutMS
      socket_timeout?: number; // socketTimeoutMS
      server_timeout?: number; // serverSelectionTimeoutMS
  }

Authentication
==============

- `Connection <https://www.mongodb.com/docs/drivers/node/current/security/authentication>`_

::

  {
    "dataSource": {
      "uri": "mongodb://<username>@<password>:localhost:27017",
      /* OR */
      "credential": "main", // squared.db.json
      /* OR */
      "credential": {
        "server": "localhost:27017", // OR: 0.0.0.0
        /* OR */
        "hostname": "cluster0.abcdef.mongodb.net", // Required
        "port": 8080, // Default is "27017"

        "username": "**********",
        "password": "**********",
        /* OR */
        "auth": {
          "username": "**********",
          "password": "**********"
        },

        "options": {/* MongoClientOptions */},

        /* Optional (override) */
        "protocol": "mongodb+srv:", // "mongodb:" (default)

        "authMechanism": "MONGODB-AWS",
        "authMechanismProperties": { "AWS_SESSION_TOKEN": "**********" },
        "authSource": "$external",

        "tlsCertificateKeyFile": "/path/to/tls/x509/key.pem",
        "tlsCertificateKeyFilePassword": "",
        "tlsCAFile": "",
        "tlsCRLFile": "",
        "tlsAllowInvalidHostnames": false,
        "tlsAllowInvalidCertificates": false,
        "tlsInsecure": false
      }
    }
  }

Example usage
=============

- `Query <https://www.mongodb.com/docs/compass/query/filter>`_

::

  {
    "selector": "img",
    "type": "attribute",
    "dataSource": {
      "source": "mongodb",
      "credential": {/* Authentication */},
      "table": "demo",

      "name": "nodejs", // Database name (optional)

      "id": "1", // Alias for "_id"
      /* OR */
      "query": {
        "id": {
          "$eq": "1"
        },
        "name": {
          "$regex": "mongodb.*\\.com", // $regex: /mongodb.*\.com/si
          "$options": "si"
        },
        "start_date": {
          "$gt": "new Date('2021-01-01')" // new Date("2021-01-01")
        },
        "$in": ["new RegExp(^mongodb, i)"], // Quotes are optional [/^mongodb/i]
        "$where": "function() { return this.name == 'mongodb.com'; }" // "async" is supported
      },

      /* Result: { "item_src": "mongo.png", "item_alt": "MongoDB" } */
      "value": {
        "src": "item_src",
        "alt": "item_alt"
      },

      "usePool": true,
      "options": {
        "minPoolSize": 0,
        "maxPoolSize": 10
      },

      /* Update */
      "id": "1", // Same as item retrieved
      /* OR */
      "query": {/* Filter<Document> */},

      "updateType": 0, // db.findOneAndUpdate
      "updateType": 1, // limit > 1 ? db.updateMany : db.findOneAndUpdate
      "updateType": 2, // db.findOneAndReplace
      "updateType": 3, // db.findOneAndDelete
      "update": {/* UpdateFilter<Document> */},

      "update": [/* Document */, /* Document */] // Not related to query (db.insertMany)
    }
  }

@pi-r/mongodb
=============

.. versionadded:: 0.14.0

  - *NPM* package **mongodb** was upgraded from *7.10* to :target:`8.0` with a :alt:`NodeJS 22.24` requirement.

.. versionremoved:: 0.14.0

  - *MongoDBDataSource* property **timeoutMS** is no longer supported by **MongoClient**.

.. versionadded:: 0.12.0

  - *MongoDBDataSource* property **withFields** for use with projections was created.
  - *MongoDBDataSource* property **timeoutMS** for limiting the duration of a single command operation was created.
  - `MongoDB Stable API <https://www.mongodb.com/docs/drivers/node/current/connect/connection-options/stable-api>`_ can be applied globally to every *MongoClient* instance through **MONGODB_SERVER_API** as :alt:`JSON`. [#]_

.. versionchanged:: 0.12.0

  - ``BREAKING`` *MongoDB* object **CommandOperationOptions** is no longer coerced into *JS* native objects.
  - **Db** instance abort signal is attached to these commands:

    .. hlist::
      :columns: 2

      - collection.find
      - collection.aggregate
      - db.command

.. versionadded:: 0.11.0

  - *NPM* package **mongodb** was upgraded from *6.2* to :target:`7.1` with a :alt:`NodeJS 20.19` requirement.

.. versionadded:: 0.10.2

  - *MongoDBDataSource* property **distinct** for using a specified field across a single collection was created.
  - *MongoDBDataSource* property **driverInfo** for driver information :alt:`(name/version/platform)` was created.

.. versionadded:: 0.10.0

  - *DbPool* static property **CACHE_IGNORE** through :target:`@pi-r/mongodb/client/pool` as :alt:`keyof MongoClientOptions` was implemented.

.. versionadded:: 0.9.0

  - *MongoDBDataSource* property **bulkWrite** for multiple writes in a series as :alt:`ClientBulkWriteModel[]` was created.

.. versionadded:: 0.8.0

  - *DbPool* static property **CACHE_UNUSED** through :target:`@pi-r/mongodb/client/pool` as :alt:`keyof MongoClientOptions` was implemented.

.. [#] MONGODB_SERVER_API='{"version":"1","strict":true,"deprecationErrors":true}' | MONGODB_SERVER_API=1