cmake_minimum_required(VERSION 3.10)

project(XmpMetadataEditor)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(PkgConfig REQUIRED)
pkg_check_modules(GTK4 REQUIRED gtk4)
pkg_check_modules(JSONCPP REQUIRED jsoncpp)
pkg_check_modules(LIBEXIV2 REQUIRED exiv2)

include_directories(${GTK4_INCLUDE_DIRS} ${JSONCPP_INCLUDE_DIRS} ${LIBEXIV2_INCLUDE_DIRS})
link_directories(${GTK4_LIBRARY_DIRS} ${JSONCPP_LIBRARY_DIRS} ${LIBEXIV2_LIBRARY_DIRS})

add_executable(kyodo-meta kyodo-meta.cpp)

target_compile_options(kyodo-meta PRIVATE ${GTK4_CFLAGS_OTHER})

target_link_libraries(kyodo-meta ${GTK4_LIBRARIES} ${JSONCPP_LIBRARIES} ${LIBEXIV2_LIBRARIES})
