cmake_minimum_required(VERSION 3.20)

set(NAME glpk)
set(VERSION 5.0)
set(EXT tar.gz)
set(SHA1 3a85b1e4c806b91deebfcf9a845b9308cd785d64)

project(cmeel-${NAME} VERSION ${VERSION})

# GLPK 5.0 bundles 2012 config.guess/config.sub scripts that do not recognize
# riscv64; replace them with the system copies before running ./configure.
set(GLPK_PATCH_COMMAND "")
if(CMAKE_SYSTEM_PROCESSOR MATCHES "^riscv64")
  file(GLOB CONFIG_GUESS "/usr/share/automake-*/config.guess"
       "/usr/share/misc/config.guess" "/usr/lib/rpm/redhat/config.guess")
  file(GLOB CONFIG_SUB "/usr/share/automake-*/config.sub"
       "/usr/share/misc/config.sub" "/usr/lib/rpm/redhat/config.sub")
  if(CONFIG_GUESS AND CONFIG_SUB)
    list(GET CONFIG_GUESS 0 CONFIG_GUESS_PATH)
    list(GET CONFIG_SUB 0 CONFIG_SUB_PATH)
    set(GLPK_PATCH_COMMAND
        PATCH_COMMAND "${CMAKE_COMMAND}" "-E" "copy" "${CONFIG_GUESS_PATH}"
        "${CONFIG_SUB_PATH}" "<SOURCE_DIR>")
  endif()
endif()

include(ExternalProject)
ExternalProject_Add(
  ${NAME}
  URL "https://ftpmirror.gnu.org/gnu/${NAME}/${NAME}-${VERSION}.${EXT}"
  URL_HASH "SHA1=${SHA1}"
  DOWNLOAD_EXTRACT_TIMESTAMP ON
  BUILD_IN_SOURCE ON
  ${GLPK_PATCH_COMMAND}
  CONFIGURE_COMMAND "./configure" "--prefix=${CMAKE_INSTALL_PREFIX}"
  BUILD_COMMAND "make"
  TEST_COMMAND "make" "check"
  INSTALL_COMMAND "make" "install"
  COMMAND "${CMAKE_COMMAND}" "-E" "rm"
          "${CMAKE_INSTALL_PREFIX}/lib/lib${NAME}.la")

# dummy file for install target
install(FILES README.md DESTINATION share/cmeel-${NAME}/)
