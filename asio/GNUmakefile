# Standard stuff

MAKEFLAGS+= --no-builtin-rules          # Disable the built-in implicit rules.
MAKEFLAGS+= --no-builtin-variables      # Disable the built-in variable settings.
MAKEFLAGS+= --warn-undefined-variables  # Warn when an undefined variable is referenced.
.SUFFIXES:                              # Disable all suffix rules.
########################################################################################

ifeq ($(origin CXX),default)
  export CXX:= clang++-23
  export CC:= clang-23
  export CXXFLAGS:= -stdlib=libc++
endif

# TODO: export CMAKE_CXX_COMPILER_LAUNCHER=ccache
# TODO: export CMAKE_C_COMPILER_LAUNCHER=ccache
export CMAKE_BUILD_TYPE?=Release
export CMAKE_CONFIG_TYPE?=Release
export CMAKE_CONFIGURATION_TYPES="Release;Debug"
export CMAKE_EXPORT_COMPILE_COMMANDS:=YES
export CMAKE_GENERATOR?=Ninja

export CTEST_OUTPUT_ON_FAILURE=YES

export CMAKE_INSTALL_PREFIX:=$(CURDIR)/stagedir
export CMAKE_PREFIX_PATH:=$(CURDIR)/stagedir:${CMAKE_PREFIX_PATH}

export hostSystemName=$(shell uname)

.PHONY: all check ci-test clean format mostlyclean distclean
all: .init
	cmake --workflow --preset dev --fresh
	ln -fs build/dev/compile_commands.json .

check:
	run-clang-tidy -p build/dev -checks='-*,misc-header-*,misc-include-*,modernize-*' src/tests src/examples
	# ninja -C build/dev spell-check
	# ninja -C build/dev format-check

format: .init
	git ls-files ::*CMakeLists.txt ::cmake/*.cmake | xargs gersemi -i --no-warn-about-unknown-commands

ci-test:
	cmake --preset ci-${hostSystemName}
	cmake --build build
	cmake --install build --prefix $(CURDIR)/stagedir
	cmake -G Ninja -B build/tests -S src/tests
	cmake --build build/tests
	ctest --test-dir build/tests

.init: requirements.txt .CMakeUserPresets.json
	perl -p -e 's/<hostSystemName>/${hostSystemName}/;' .CMakeUserPresets.json > CMakeUserPresets.json
	# -pip3 install --upgrade -r requirements.txt
	touch .init

clean:
	rm -rf build

distclean: mostlyclean
	rm -rf stagedir

mostlyclean:
	rm -rf .cache .init build *.log compile_commands.json
	find . -name '*~' -delete

GNUmakefile :: ;
*.txt :: ;
*.json :: ;

# Anything we don't know how to build will use this rule.
% ::
	ninja --version
	ninja -C build/dev $(@) -v
