==========
@e-mc/use
==========

.. rst-class:: first-center

====================== ========= ================== ======================================
       Component        Version       Modules                    Dependencies
====================== ========= ================== ======================================
*cpu-mem*               0.15.0    module             chalk
file-type               0.15.0    module compress    file-type
form-data               0.15.0    request            combined-stream file-type mime-types
**parse-http-status**   0.15.0    request            
parse-ip                0.15.0    core               ipaddr.js
parse-string            0.15.0    document request   fast-xml-parser js-yaml json5 toml
====================== ========= ================== ======================================

.. note:: Components in **bold** are for customizations and have fallback implementations. *Italic* are visual only and have no effect on output.

Interface
=========

.. highlight:: typescript

cpu-mem
-------

.. code-block::
  :caption: `View Source <https://www.unpkg.com/@e-mc/use/cpu-mem.d.ts>`_

  import type { CpuMemExtras } from ".";

  function initCpuUsage(target?: object | symbol, thread?: boolean): NodeJS.CpuUsage;
  function purgeMemory(): void;
  function send(target: (object | symbol)[], cpuUsage: boolean, memUsage: boolean, extras?: CpuMemExtras): string | undefined;

file-type
---------

.. code-block::
  :caption: `View Source <https://www.unpkg.com/@e-mc/use/file-type.d.ts>`_

  import type { FileTypeExtras, FileTypeResult } from ".";

  function send(data: string | Buffer | Uint8Array | ArrayBuffer | Readable | ReadableStream | Blob, extras?: FileTypeExtras): Promise<FileTypeResult | undefined>;

form-data
---------

.. code-block::
  :caption: `View Source <https://www.unpkg.com/@e-mc/use/form-data.d.ts>`_

  import type { FormDataExtras, FormDataResult } from ".";

  import type { PostFileParts } from "@e-mc/types/lib/request";

  function send(form: FormData | null, parts: PostFileParts, extras: FormDataExtras): Promise<FormDataResult>;

parse-http-status
-----------------

.. code-block::
  :caption: `View Source <https://www.unpkg.com/@e-mc/use/parse-http-status.d.ts>`_

  function send(code: number): string | undefined;

parse-ip
--------

.. code-block::
  :caption: `View Source <https://www.unpkg.com/@e-mc/use/parse-ip.d.ts>`_

  import type { ParseIpExtras } from ".";

  function send(value: string, extras?: ParseIpExtras): string;

parse-string
------------

.. code-block::
  :caption: `View Source <https://www.unpkg.com/@e-mc/use/parse-string.d.ts>`_

  import type { ParseStringExtras } from ".";

  function send(source: string, extras?: ParseStringExtras): unknown;

Environment Variables
=====================

.. rst-class:: first-center

================= ================ =======
      Name         Description      Value
================= ================ =======
NO_EMC_USE         skip initial     any
NO_EMC_USE_HOIST   ignore nested    any
================= ================ =======

References
==========

- https://www.unpkg.com/@e-mc/types/lib/index.d.ts
- https://www.unpkg.com/@e-mc/types/lib/request.d.ts

* https://developer.mozilla.org/en-US/docs/Web/API/FormData