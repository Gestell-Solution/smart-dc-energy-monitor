cmake_minimum_required(VERSION 3.16)

set(SRC_DIR ${CMAKE_CURRENT_LIST_DIR}/Src)

# Each entry is a single ESP-IDF component directory.
set(EXTRA_COMPONENT_DIRS
    ${SRC_DIR}/main
    ${SRC_DIR}/components/config
    ${SRC_DIR}/components/mcal/mcal_i2c
    ${SRC_DIR}/components/mcal/mcal_gpio
    ${SRC_DIR}/components/mcal/mcal_timer
    ${SRC_DIR}/components/mcal/mcal_nvs
    ${SRC_DIR}/components/mcal/mcal_wifi
    ${SRC_DIR}/components/mcal/mcal_mqtt
    ${SRC_DIR}/components/hal/hal_power_sensor
    ${SRC_DIR}/components/hal/hal_display
    ${SRC_DIR}/components/hal/hal_alert_io
    ${SRC_DIR}/components/hal/hal_storage
    ${SRC_DIR}/components/hal/hal_net
    ${SRC_DIR}/components/hal/hal_clock
    ${SRC_DIR}/components/srv/srv_connectivity
    ${SRC_DIR}/components/srv/srv_persist
    ${SRC_DIR}/components/app/app_measure
    ${SRC_DIR}/components/app/app_energy
    ${SRC_DIR}/components/app/app_alarm
    ${SRC_DIR}/components/app/app_ui
    ${SRC_DIR}/components/app/app_mqtt_api
)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(esp32_dc_energy_monitor)
