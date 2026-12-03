=============
@e-mc/request
=============

Interface
=========

.. highlight:: typescript

.. code-block::
  :caption: `View Source <https://www.unpkg.com/@e-mc/types/lib/index.d.ts>`_
  :emphasize-lines: 43-46,71

  import type { IModule, ModuleConstructor } from "./index";
  import type { HttpAdapterConstructor, HttpAgentSettings, HttpProtocolVersion, HttpRequestClient, InternetProtocolVersion } from "./http";
  import type { ApplyOptions, Aria2Options, HeadersOnCallback, HostConfig, OpenOptions, PatchOptions, PostFileParts, PostOptions, ProxySettings, PutOptions, RcloneOptions, ReadExpectType, RequestInit, StatusOnCallback } from "./request";
  import type { DnsLookupSettings, RequestModule, RequestSettings } from "./settings";

  import type { ClientRequest, OutgoingHttpHeaders } from "node:http";
  import type { LookupFunction } from "node:net";
  import type { Writable } from "node:stream";

  interface IRequest extends IModule {
      module: RequestModule;
      startTime: number;
      acceptEncoding: boolean;
      keepAlive: boolean | null;
      readTimeout: number;
      readExpect: ReadExpectType;
      proxy: ProxySettings | null;
      init(config?: RequestInit): this;
      apply(options: ApplyOptions): this;
      addDns(hostname: string, address: string, timeout: number): void;
      addDns(hostname: string, address: string, family?: string, timeout?: number): void;
      lookupDns(hostname: string): LookupFunction;
      proxyOf(uri: string, localhost?: boolean): ProxySettings | undefined;
      statusOn(name: number | number[], callback: StatusOnCallback): void;
      statusOn(name: number | number[], globUrl: string, callback: StatusOnCallback): void;
      headersOn(name: string | string[], callback: HeadersOnCallback): void;
      headersOn(name: string | string[], globUrl: string, callback: HeadersOnCallback): void;
      headersOf(uri: string): OutgoingHttpHeaders | undefined;
      aria2c(uri: string | URL, pathname: string | URL): Promise<string[]>;
      aria2c(uri: string | URL, options?: Aria2Options): Promise<string[]>;
      rclone(uri: string, pathname: string | URL): Promise<string[]>;
      rclone(uri: string, options?: RcloneOptions): Promise<string[]>;
      json(uri: string | URL, options?: OpenOptions): Promise<object | null>;
      blob(uri: string | URL, options?: OpenOptions): Promise<Blob | null>;
      pipe(uri: string | URL, to: Writable, options?: OpenOptions): Promise<null>;
      opts(url: string | URL, options?: OpenOptions): HostConfig;
      open(uri: string | URL, options: OpenOptions): HttpRequestClient;
      head(uri: string | URL, options?: OpenOptions): ClientRequest;
      put(uri: string | URL, data: unknown, options: PutOptions): Promise<Buffer | string | null>;
      put(uri: string | URL, data: unknown, contentType?: string, options?: PutOptions): Promise<Buffer | string | null>;
      patch(uri: string | URL, data: unknown, options: PatchOptions): Promise<Buffer | string | null>;
      patch(uri: string | URL, data: unknown, contentType?: string, options?: PatchOptions): Promise<Buffer | string | null>;
      post(uri: string | URL, parts: PostFileParts): Promise<Buffer | string | null>;
      post(uri: string | URL, form: Record<string, unknown>, parts: PostFileParts): Promise<Buffer | string | null>;
      post(uri: string | URL, data: unknown, options: PostOptions): Promise<Buffer | string | null>;
      post(uri: string | URL, data: unknown, contentType?: string, options?: PostOptions): Promise<Buffer | string | null>;
      get(uri: string | URL, options?: OpenOptions): Promise<Buffer | object | string | null>;
      detach(singleton?: boolean): void;
      reset(): void;
      close(): void;
      set adapter(value: HttpAdapterConstructor);
      set agentTimeout(value);
      get agentTimeout(): number;
      set httpVersion(value);
      get httpVersion(): HttpProtocolVersion | null;
      set ipVersion(value);
      get ipVersion(): InternetProtocolVersion;
      get settings(): RequestSettings;
  }

  interface RequestConstructor extends ModuleConstructor {
      readCACert(value: string, cache?: boolean): string;
      readTLSKey(value: string, cache?: boolean): string;
      readTLSCert(value: string, cache?: boolean): string;
      isCert(value: string): boolean;
      /** @deprecated @e-mc/request/util */
      fromURL(url: URL, value: string): string;
      /** @deprecated @e-mc/request/util */
      fromStatusCode(value: number | string): string;
      defineHttpAgent(options: HttpAgentSettings): void;
      defineDnsLookup(options: DnsLookupSettings, clear?: boolean): void;
      defineHttpAdapter(module: unknown): void;
      isRclone(value: string | URL): boolean;
      getAria2Path(): string;
      getRclonePath(): string;
      readonly prototype: IRequest;
      new(module?: RequestModule): IRequest;
  }

Changelog
=========

.. versionadded:: 0.15.0

 - *OpenOptions* :alt:`property` **format** value ":lower:`auto`" uses *HTTP* response header :target:`Content-Type` to parse the response body into an object.
 - *OpenOptions* :alt:`property` **format** can be used as an *HTTP* request header :target:`Accept` with response parsed as ":lower:`auto`".

.. versionchanged:: 0.15.0

  - ``BREAKING`` *HTTP* :ref:`POST <references-mdn-multipart>` when using :target:`Content-Type` as :alt:`multipart/form-data` depends on package :doc:`@e-mc/use <use>` or equivalent method.
  - *HTTP* native Agent **proxyEnv** is used when **NODE_USE_ENV_PROXY=1** is detected.
  - *RequestConstructor* :alt:`function` **defineDnsLookup** options property :target:`family` as :alt:`DnsLookupSettings` when used with values ":lower:`IPv4`" | ":lower:`IPv6`" will set *LookupOptions* as :alt:`node:dns` property :target:`order` to ":lower:`ipv4first`" | ":lower:`ipv6first`".

.. versionadded:: 0.14.3

  - *IRequest* :alt:`function` **patch** for *HTTP* method :target:`PATCH` was created.

.. versionadded:: 0.13.9

  - *IRequest* :alt:`function` **blob** for native :target:`Blob/File` buffer instance was created.

.. note:: Backported: 0.12.16

.. versionremoved:: 0.13.0

  - *NPM* package **zstd-codec** is no longer available for :target:`Zstd` compression. [#zstd]_

.. versionchanged:: 0.13.0

  - *IRequest* :alt:`function` **aria2c** | **rclone** argument :target:`pathname` can accept a :ref:`URL <references-nodejs-url>` instance.

.. versionadded:: 0.12.3

  - *RequestConstructor* :alt:`function` **isRclone** for URI detection was created.

.. versionadded:: 0.12.0

  - *IRequest* :alt:`function` **rclone** for pre-configured cloud storage transfers was created.

.. versionadded:: 0.11.0

  - *IRequest* :alt:`property` setter **adapter** for the local *HTTP* implementation as :alt:`IHttpAdapter` was created.
  - *RequestConstructor* :alt:`function` **defineHttpAdapter** for the global *HTTP* implementation as :alt:`IHttpAdapter` was created.
  - *IRequest* :alt:`function` **get** supports :target:`Zstd` decompression for *Content-Encoding*. [#zstd]_

.. deprecated:: 0.11.0

  - *RequestConstructor* :alt:`function` **fromURL** | **fromStatusCode** were relocated into the utility package.

.. versionadded:: 0.10.3

  - *IRequest* :alt:`function` **put** for *HTTP* method :target:`PUT` was created.

.. versionchanged:: 0.9.0

  - *RequestInit* property **requestTimeout** was renamed :target:`readTimeout`.

.. versionadded:: 0.8.2

  - *IRequest* :alt:`function` **statusOn** was created.

.. versionadded:: 0.8.1

  - *IRequest* :alt:`function` **headersOn** was created.

Settings
========

.. code-block::
  :caption: `View JSON <https://www.unpkg.com/squared-express/dist/squared.json>`_

  import type { PermittedDirectories } from "./core";
  import type { SecureConfig } from "./http";
  import type { PurgeComponent } from "./settings";

  import type { LookupAddress } from "node:dns";
  import type { AgentOptions, OutgoingHttpHeaders } from "node:http";

  interface RequestModule {
      handler: "@e-mc/request";
      timeout?: number | string;
      read_timeout?: number | string;
      max_concurrent_streams?: number | string;
      agent?: {
          keep_alive?: boolean;
          keep_alive_interval?: number | string;
          timeout?: number | string;
          proxy_env?: AgentOptions["proxyEnv"];
      };
      connect?: {
          timeout?: number | string;
          retry_wait?: number | string;
          retry_after?: number | string;
          retry_limit?: number;
          redirect_limit?: number;
      };
      dns?: {
          family?: number;
          expires?: number | string;
          resolve?: Record<string, Partial<LookupAddress>>;
      };
      use?: {
          http_version?: 1 | 2;
          accept_encoding?: boolean;
      };
      proxy?: {
          address?: string;
          port?: number;
          origin?: string;
          username?: string;
          password?: string;
          include?: string[];
          exclude?: string[];
          keep_alive?: boolean;
          keep_alive_interval?: number | string;
      };
      headers: Record<string, OutgoingHttpHeaders>;
      certs?: Record<string, SecureConfig<string | string[]>>;
      localhost?: string[];
      protocol?: {
          "http/1.1"?: string[];
          h2c?: string[];
          h2?: string[];
      };
      write_stream?: Record<string, number | string>;
      post_limit?: number | string;
      settings?: {
          broadcast_id?: string | string[];
          time_format?: "readable" | "relative" | "none";
          purge?: PurgeComponent;
      }
  }

  interface DownloadModule {
      expires?: number | string;
      aria2?: {
          bin?: string | false;
          exec?: {
              uid?: number;
              gid?: number;
          };
          update_status?: number | { interval?: number; broadcast_only?: boolean };
          max_concurrent_downloads?: number;
          max_connection_per_server?: number;
          check_integrity?: boolean;
          bt_stop_timeout?: number;
          bt_tracker_connect_timeout?: number;
          bt_tracker_timeout?: number;
          min_split_size?: string;
          disk_cache?: number | string;
          lowest_speed_limit?: number | string;
          always_resume?: boolean;
          file_allocation?: "none" | "prealloc" | "trunc" | "falloc";
          conf_path?: string;
      };
      rclone?: {
          bin?: string | false;
          exec?: {
              uid?: number;
              gid?: number;
          };
          check_first?: boolean;
          checksum?: boolean;
          combined?: string;
          csv?: boolean;
          differ?: string;
          error?: string;
          match?: string;
          missing_on_dst?: string;
          missing_on_src?: string;
          format?: string;
          separator?: string;
          timeformat?: string;
          hash: "md5" | "SHA-1" | "DropboxHash";
          cutoff_mode?: "HARD" | "SOFT" | "CAUTIOUS";
          ignore_case_sync?: boolean;
          ignore_checksum?: boolean;
          ignore_existing?: boolean;
          ignore_size?: boolean;
          ignore_times?: boolean;
          immutable?: boolean;
          inplace?: boolean;
          max_backlog?: number;
          max_duration?: string;
          max_transfer?: string;
          metadata?: boolean;
          modify_window?: string;
          multi_thread_chunk_size?: string;
          multi_thread_cutoff?: string;
          multi_thread_streams?: number;
          multi_thread_write_buffer_size?: string;
          no_check_dest?: boolean;
          no_traverse?: boolean;
          no_update_dir_modtime?: boolean;
          no_update_modtime?: boolean;
          order_by?: string;
          refresh_times?: boolean;
          size_only?: boolean;
          streaming_upload_cutoff?: string;
          update?: boolean;
          fast_list?: boolean;
          bind?: string;
          contimeout?: string;
          disable_http2?: boolean;
          http_proxy?: string;
          timeout?: string;
          config?: string;
      };
  }

Changelog
---------

.. versionadded:: 0.14.7

  - *DownloadModule* section **rclone** properties were created:

    .. hlist::
      :columns: 4

      - match
      - missing_on_dst
      - missing_on_src
      - http_proxy

.. versionadded:: 0.14.0

  - *DownloadModule* section **rclone** properties were created:

    .. hlist::
      :columns: 4

      - format
      - separator
      - timeformat
      - order_by

.. versionadded:: 0.13.9

  - *RequestModule* property **max_concurrent_streams** for limiting *HTTP2* connections per session group was created.

.. versionchanged:: 0.13.5

  - *RequestModule* :target:`agent` properties **keep_alive_interval** | **proxy_env** for configuring the *HTTP/s* global :target:`Agent` instance were created.
  - *RequestModule* property **proxy.keep_alive_interval** for throttling the keep alive packets :alt:`(ms)` was created.

.. versionadded:: 0.13.0

  - *DownloadModule* section **rclone** properties were created:

    .. hlist::
      :columns: 4

      - combined
      - csv
      - differ
      - error
      - hash
      - no_update_modtime
      - streaming_upload_cutoff

.. versionchanged:: 0.12.0

  - *RequestModule* settings section **rclone** for cloud storage copying was created.

.. versionchanged:: 0.11.0

  - *RequestModule* property **proxy.exclude** can be prefixed with ":lower:`!`" to negate a subset of glob addresses.

.. versionadded:: 0.10.1

  - *RequestModule* property **proxy.origin** is a combined alias for :target:`address` and :target:`port`.

.. versionadded:: 0.10.0

  - *DownloadModule* property **check_integrity** in :alt:`aria2` for hash validation was implemented.
  - *RequestModule* property **write_stream** for stream size :alt:`(kb)` configuration by host was created.

Example usage
-------------

.. code-block:: javascript

  const Request = require("@e-mc/request");

  const instance = new Request({
    read_timeout: 30,
    connect: {
      timeout: 20, // Seconds
      retry_wait: 1,
      retry_after: 30,
      retry_limit: 3, // Max attempts
      redirect_limit: 10
    },
    use: {
      http_version: 2,
      accept_encoding: true
    },
    dns: {
      family: 4 // ipVersion
    },
    agent: { keep_alive: true }
  });
  request.init({ ipVersion: 6 });

  const options = {
    format: "yaml",
    httpVersion: 1,
    silent: true,
    headers: { "x-goog-user-project": "project-1" }
  };
  instance.get("http://hostname/path/config.yml", options).then(data => {
    console.log(data.property);
  });

References
==========

- https://www.unpkg.com/@e-mc/types/lib/http.d.ts
- https://www.unpkg.com/@e-mc/types/lib/request.d.ts
- https://www.unpkg.com/@e-mc/types/lib/settings.d.ts

* https://www.npmjs.com/package/@types/node

.. [#zstd] NodeJS 22.15 has native support for *Zstandard*.