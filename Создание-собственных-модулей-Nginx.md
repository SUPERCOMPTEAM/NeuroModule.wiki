# Перевод раздела документации про создание модулей

## Модули

Каждый модуль nginx находится в отдельной директории, которая содержит как минимум два файла: конфигурационный файл и файл с исходным кодом модуля. Конфигурационный файл содержит всю информацию, необходимую для интеграции модуля в nginx, например:

```
ngx_module_type=CORE
ngx_module_name=ngx_foo_module
ngx_module_srcs="$ngx_addon_dir/ngx_foo_module.c"

. auto/module

ngx_addon_name=$ngx_module_name
```

Файл конфигурации - это сценарий оболочки POSIX, который может устанавливать и получать доступ к следующим переменным:

- ngx_module_type — тип модуля для сборки. Возможные значения: CORE, HTTP, HTTP_FILTER, HTTP_INIT_FILTER, HTTP_AUX_FILTER, MAIL, STREAM или MISC.
- ngx_module_name — имена модулей. Чтобы собрать несколько модулей из набора исходных файлов, укажите список имён, разделенных пробелами. Первое имя указывает имя выходного двоичного файла для динамического модуля. Имена в списке должны совпадать с именами, используемыми в исходном коде.
- ngx_addon_name — имя модуля, как оно отображается в выводе на консоли из скрипта configure.
- ngx_module_srcs — список исходных файлов, разделенных пробелами, используемых для компиляции модуля. Переменная $ngx_addon_dir может использоваться для обозначения пути к директории модуля.
- ngx_module_incs — пути include, необходимые для сборки модуля
- ngx_module_deps — список зависимостей модуля, разделенный пробелами. Обычно это список заголовочных файлов.
- ngx_module_libs — список библиотек, разделенный пробелами, для связывания с модулем. Например, используйте ngx_module_libs=-lpthread для связывания библиотеки libpthread. Могут использоваться следующие макросы для связывания с теми же библиотеками, что и nginx: LIBXSLT, LIBGD, GEOIP, PCRE, OPENSSL, MD5, SHA1, ZLIB и PERL.
- ngx_module_link — переменная, установленная системой сборки в DYNAMIC для динамического модуля или ADDON для статического модуля и используемая для определения различных действий в зависимости от типа связывания.
- ngx_module_order — порядок загрузки модуля; полезно для типов модулей HTTP_FILTER и HTTP_AUX_FILTER. Формат для этой опции - список модулей, разделенных пробелами. Все модули в списке после имени текущего модуля окажутся после него в глобальном списке модулей, что устанавливает порядок инициализации модулей. Для модулей фильтров более поздняя инициализация означает более раннее выполнение.
Обычно в качестве ссылок используются следующие модули. ngx_http_copy_filter_module читает данные для других фильтрующих модулей и размещается ближе к концу списка, так что он является одним из первых, который выполняется. ngx_http_write_filter_module записывает данные в клиентский сокет и размещается ближе к вершине списка, и является последним, который выполняется.

По умолчанию модули фильтров размещаются перед ngx_http_copy_filter в списке модулей, чтобы обработчик фильтра выполнялся после обработчика копирования фильтра. Для других типов модулей по умолчанию используется пустая строка.

Чтобы статически скомпилировать модуль в nginx, используйте аргумент --add-module=/path/to/module в скрипте configure. Чтобы скомпилировать модуль для последующей динамической загрузки в nginx, используйте аргумент --add-dynamic-module=/path/to/module.

## Модули ядра
Модули являются строительными блоками nginx, и большая часть его функциональности реализована в виде модулей. Исходный файл модуля должен содержать глобальную переменную типа ngx_module_t, которая определяется следующим образом:

```c
struct ngx_module_s {

    /* private part is omitted */

    void                 *ctx;
    ngx_command_t        *commands;
    ngx_uint_t            type;

    ngx_int_t           (*init_master)(ngx_log_t *log);

    ngx_int_t           (*init_module)(ngx_cycle_t *cycle);

    ngx_int_t           (*init_process)(ngx_cycle_t *cycle);
    ngx_int_t           (*init_thread)(ngx_cycle_t *cycle);
    void                (*exit_thread)(ngx_cycle_t *cycle);
    void                (*exit_process)(ngx_cycle_t *cycle);

    void                (*exit_master)(ngx_cycle_t *cycle);

    /* stubs for future extensions are omitted */
};
```

Пропущенная часть включает версию модуля и подпись и заполняется с использованием предопределенного макроса NGX_MODULE_V1.

Каждый модуль хранит свои приватные данные в поле ctx, распознает конфигурационные директивы, указанные в массиве commands, и может быть вызван на определенных этапах жизненного цикла nginx. Жизненный цикл модуля состоит из следующих событий:

- Обработчики директив конфигурации вызываются по мере их появления в конфигурационных файлах в контексте главного процесса.
- После успешного разбора конфигурации вызывается обработчик init_module в контексте главного процесса. Обработчик init_module вызывается в главном процессе каждый раз при загрузке конфигурации.
- Master-процесс создает один или несколько рабочих процессов, и в каждом из них вызывается обработчик init_process.
- Когда worker-процесс получает команду завершения работы или прекращения работы от главного, он вызывает обработчик exit_process.
- Master-процесс вызывает обработчик exit_master перед выходом.

Поскольку потоки используются в nginx только как вспомогательное средство ввода/вывода со своим собственным API, обработчики init_thread и exit_thread в настоящее время не вызываются. Также нет обработчика init_master, так как он был бы ненужным перегрузом.

Тип модуля точно определяет, что хранится в поле ctx. Его значение является одним из следующих типов:

- NGX_CORE_MODULE
- NGX_EVENT_MODULE
- NGX_HTTP_MODULE
- NGX_MAIL_MODULE
- NGX_STREAM_MODULE

NGX_CORE_MODULE является наиболее базовым и, следовательно, наиболее общим и низкоуровневым типом модуля. Другие типы модулей реализованы на его основе и предоставляют более удобный способ работы с соответствующими доменами, такими как обработка событий или HTTP-запросов.

Набор основных модулей включает модули ngx_core_module, ngx_errlog_module, ngx_regex_module, ngx_thread_pool_module и ngx_openssl_module. HTTP-модуль, потоковый модуль, почтовый модуль и модули событий также являются основными модулями. Контекст модуля ядра определяется как:

```c
typedef struct {
    ngx_str_t             name;
    void               *(*create_conf)(ngx_cycle_t *cycle);
    char               *(*init_conf)(ngx_cycle_t *cycle, void *conf);
} ngx_core_module_t;
```

где name - это строка имени модуля, create_conf и init_conf - указатели на функции, которые создают и инициализируют конфигурацию модуля соответственно. Для основных модулей nginx вызывает create_conf перед разбором новой конфигурации и init_conf после успешного разбора всей конфигурации. Типичная функция create_conf выделяет память для конфигурации и устанавливает значения по умолчанию.

Например, упрощенный модуль с именем ngx_foo_module может выглядеть так:

```c
/*
 * Copyright (C) Author.
 */


#include <ngx_config.h>
#include <ngx_core.h>


typedef struct {
    ngx_flag_t  enable;
} ngx_foo_conf_t;


static void *ngx_foo_create_conf(ngx_cycle_t *cycle);
static char *ngx_foo_init_conf(ngx_cycle_t *cycle, void *conf);

static char *ngx_foo_enable(ngx_conf_t *cf, void *post, void *data);
static ngx_conf_post_t  ngx_foo_enable_post = { ngx_foo_enable };


static ngx_command_t  ngx_foo_commands[] = {

    { ngx_string("foo_enabled"),
      NGX_MAIN_CONF|NGX_DIRECT_CONF|NGX_CONF_FLAG,
      ngx_conf_set_flag_slot,
      0,
      offsetof(ngx_foo_conf_t, enable),
      &ngx_foo_enable_post },

      ngx_null_command
};


static ngx_core_module_t  ngx_foo_module_ctx = {
    ngx_string("foo"),
    ngx_foo_create_conf,
    ngx_foo_init_conf
};


ngx_module_t  ngx_foo_module = {
    NGX_MODULE_V1,
    &ngx_foo_module_ctx,                   /* module context */
    ngx_foo_commands,                      /* module directives */
    NGX_CORE_MODULE,                       /* module type */
    NULL,                                  /* init master */
    NULL,                                  /* init module */
    NULL,                                  /* init process */
    NULL,                                  /* init thread */
    NULL,                                  /* exit thread */
    NULL,                                  /* exit process */
    NULL,                                  /* exit master */
    NGX_MODULE_V1_PADDING
};


static void *
ngx_foo_create_conf(ngx_cycle_t *cycle)
{
    ngx_foo_conf_t  *fcf;

    fcf = ngx_pcalloc(cycle->pool, sizeof(ngx_foo_conf_t));
    if (fcf == NULL) {
        return NULL;
    }

    fcf->enable = NGX_CONF_UNSET;

    return fcf;
}


static char *
ngx_foo_init_conf(ngx_cycle_t *cycle, void *conf)
{
    ngx_foo_conf_t *fcf = conf;

    ngx_conf_init_value(fcf->enable, 0);

    return NGX_CONF_OK;
}


static char *
ngx_foo_enable(ngx_conf_t *cf, void *post, void *data)
{
    ngx_flag_t  *fp = data;

    if (*fp == 0) {
        return NGX_CONF_OK;
    }

    ngx_log_error(NGX_LOG_NOTICE, cf->log, 0, "Foo Module is enabled");

    return NGX_CONF_OK;
}
```

## Настройка директив

Тип ngx_command_t определяет одну директиву конфигурации. Каждый модуль, поддерживающий конфигурацию, предоставляет массив таких структур, описывающих способы обработки аргументов и вызываемые обработчики:

```c
typedef struct ngx_command_s  ngx_command_t;

struct ngx_command_s {
    ngx_str_t             name;
    ngx_uint_t            type;
    char               *(*set)(ngx_conf_t *cf, ngx_command_t *cmd, void *conf);
    ngx_uint_t            conf;
    ngx_uint_t            offset;
    void                 *post;
};
```

Завершается массив специальным значением ngx_null_command. name - это имя директивы, как оно появляется в файле конфигурации, например "worker_processes" или "listen". type - это битовое поле флагов, указывающих количество аргументов, принимаемых директивой, ее тип и контекст, в котором она появляется. flags:

- NGX_CONF_NOARGS — Директива не принимает аргументов.
- NGX_CONF_1MORE — Директива принимает один или более аргументов.
- NGX_CONF_2MORE — Директива принимает два или более аргументов.
- NGX_CONF_TAKE1..NGX_CONF_TAKE7 — Директива принимает ровно указанное количество аргументов.
- NGX_CONF_TAKE12, NGX_CONF_TAKE13, NGX_CONF_TAKE23, NGX_CONF_TAKE123, NGX_CONF_TAKE1234 — Директива может принимать разное количество аргументов. Варианты ограничены указанными числами. Например, NGX_CONF_TAKE12 означает, что она принимает один или два аргумента.

Флаги типов директив:

- NGX_CONF_BLOCK — Директива является блоком, то есть может содержать другие директивы внутри своих открывающих и закрывающих скобок, или даже реализовать свой собственный парсер для обработки содержимого внутри.
- NGX_CONF_FLAG — Директива принимает булево значение, либо on, либо off.
Контекст директивы определяет, где она может появляться в конфигурации:

- NGX_MAIN_CONF — В верхнем уровне контекста.
- NGX_HTTP_MAIN_CONF — В блоке http.
- NGX_HTTP_SRV_CONF — В блоке server внутри блока http.
- NGX_HTTP_LOC_CONF — В блоке location внутри блока http.
- NGX_HTTP_UPS_CONF — В блоке upstream внутри блока http.
- NGX_HTTP_SIF_CONF — В блоке if внутри блока server в блоке http.
- NGX_HTTP_LIF_CONF — В блоке if внутри блока location в блоке http.
- NGX_HTTP_LMT_CONF — В блоке limit_except в блоке http.
- NGX_STREAM_MAIN_CONF — В блоке stream.
- NGX_STREAM_SRV_CONF — В блоке server внутри блока stream.
- NGX_STREAM_UPS_CONF — В блоке upstream внутри блока stream.
- NGX_MAIL_MAIN_CONF — В блоке mail.
- NGX_MAIL_SRV_CONF — В блоке server внутри блока mail.
- NGX_EVENT_CONF — В блоке event.
- NGX_DIRECT_CONF — Используется модулями, которые не создают иерархию контекстов и имеют только одну глобальную конфигурацию. Эта конфигурация передается обработчику как аргумент conf.

Парсер конфигурации использует эти флаги для выдачи ошибки в случае неправильно расположенной директивы и вызывает обработчики директив с правильным указателем конфигурации, так что одни и те же директивы в разных местах могут хранить свои значения в разных местах.

Поле set определяет обработчик, который обрабатывает директиву и сохраняет разобранные значения в соответствующей конфигурации. Существует ряд функций, выполняющих общие преобразования:

- ngx_conf_set_flag_slot — Преобразует литеральные строки on и off в значение ngx_flag_t со значениями 1 или 0 соответственно.
- ngx_conf_set_str_slot — Сохраняет строку как значение типа ngx_str_t.
- ngx_conf_set_str_array_slot — Добавляет значение в массив ngx_array_t строк ngx_str_t. Массив создается, если он еще не существует.
- ngx_conf_set_keyval_slot — Добавляет пару ключ-значение в массив ngx_array_t пар ключ-значение ngx_keyval_t. Первая строка становится ключом, а вторая - значением. Массив создается, если он еще не существует.
- ngx_conf_set_num_slot — Преобразует аргумент директивы в значение ngx_int_t.
- ngx_conf_set_size_slot — Преобразует размер в значение size_t, выраженное в байтах.
- ngx_conf_set_off_slot — Преобразует смещение в значение off_t, выраженное в байтах.
- ngx_conf_set_msec_slot — Преобразует время в значение ngx_msec_t, выраженное в миллисекундах.
- ngx_conf_set_sec_slot — Преобразует время в значение time_t, выраженное в секундах.
- ngx_conf_set_bufs_slot — Преобразует два предоставленных аргумента в объект ngx_bufs_t, который содержит количество и размер буферов.
- ngx_conf_set_enum_slot — Преобразует предоставленный аргумент в значение ngx_uint_t. Массив ngx_conf_enum_t с нулевым завершением, переданный в поле post, определяет допустимые строки и соответствующие целочисленные значения.
- ngx_conf_set_bitmask_slot — Преобразует предоставленные аргументы в значение ngx_uint_t. Значения масок для каждого аргумента объединяются с помощью операции ИЛИ, производя результат. Массив ngx_conf_bitmask_t с нулевым завершением, переданный в поле post, определяет допустимые строки и соответствующие значения масок.
- set_path_slot — Преобразует предоставленные аргументы в значение ngx_path_t и выполняет все необходимые инициализации. Для подробностей см. документацию по директиве proxy_temp_path.
- set_access_slot — Преобразует предоставленные аргументы в маску разрешений файла. Для подробностей см. документацию по директиве proxy_store_access.
Поле conf определяет, какая структура конфигурации передается обработчику директории. Основные модули имеют только глобальную конфигурацию и устанавливают флаг NGX_DIRECT_CONF для доступа к ней. Модули, такие как HTTP, Stream или Mail, создают иерархии конфигураций. Например, конфигурация модуля создается для контекстов server, location и if.

Поле conf определяет, какая структура конфигурации передается обработчику директории. Основные модули имеют только глобальную конфигурацию и устанавливают флаг NGX_DIRECT_CONF для доступа к ней. Модули, такие как HTTP, Stream или Mail, создают иерархии конфигураций. Например, конфигурация модуля создается для областей server, location и if.

- NGX_HTTP_MAIN_CONF_OFFSET — Конфигурация для блока http.
- NGX_HTTP_SRV_CONF_OFFSET — Конфигурация для блока server внутри блока http.
- NGX_HTTP_LOC_CONF_OFFSET — Конфигурация для блока location внутри блока http.
- NGX_STREAM_MAIN_CONF_OFFSET — Конфигурация для блока stream.
- NGX_STREAM_SRV_CONF_OFFSET — Конфигурация для блока server внутри блока stream.
- NGX_MAIL_MAIN_CONF_OFFSET — Конфигурация для блока mail.
- NGX_MAIL_SRV_CONF_OFFSET — Конфигурация для блока server внутри блока mail.
Смещение (offset) определяет смещение поля в структуре конфигурации модуля, которое содержит значения для этой конкретной директивы. Типичное использование заключается в применении макроса offsetof().

Поле post имеет два назначения: оно может использоваться для определения обработчика, который будет вызван после завершения основного обработчика, или для передачи дополнительных данных основному обработчику. В первом случае структура ngx_conf_post_t должна быть инициализирована с указателем на обработчик, например:

```c
static char *ngx_do_foo(ngx_conf_t *cf, void *post, void *data);
static ngx_conf_post_t  ngx_foo_post = { ngx_do_foo };
```

Аргумент post - это сам объект ngx_conf_post_t, а data - это указатель на значение, преобразованное из аргументов основным обработчиком с соответствующим типом.