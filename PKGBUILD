# Maintainer: redponike <proton (dot) me>
# Contributor: dilipvamsi <m.dilipvamsi at gmail dot com>
# Contributor: Aleksandar Trifunović <akstrfn at gmail dot com>
# RTX 5090 Optimized by: Sigiliant HFT

_pkgname=LightGBM
pkgbase='lightgbm-cuda-rtx5090'
pkgname=("${pkgbase}" "python-${pkgbase}")
pkgver=4.6.0
pkgrel=1
pkgdesc="Distributed gradient boosting framework optimized for RTX 5090 (CUDA sm_89)."
arch=('x86_64')
url="https://github.com/Microsoft/LightGBM"
license=('MIT')
depends=('cuda' 'gcc14' 'boost-libs' 'openmpi')
makedepends=('boost' 'cmake' 'python-build' 'python-installer' 'python-wheel' 'python-setuptools' 
             'git' 'python-scikit-build-core')
source=("${_pkgname}-${pkgver}::git+${url}.git#tag=v${pkgver}")
sha256sums=('1e2c2e8ebe9acb8b730e7ca56efddee3ee6bf11d2674efccf4bb27673e1529c0')
conflicts=('lightgbm' 'lightgbm-cuda' 'python-lightgbm' 'python-lightgbm-cuda')

prepare() {
    cd ${_pkgname}-${pkgver}
    git submodule update --init --recursive
}

build() {
    # Use GCC 14 for CUDA compatibility
    export CC="gcc-14" CXX="g++-14"

    # RTX 5090 optimized NVCC flags with C++17 compatibility
    export NVCC_FLAGS="-O3 --use_fast_math -Xptxas -O3 -gencode arch=compute_89,code=sm_89 -ccbin=g++-14 -std=c++17"
    export CUDA_NVCC_FLAGS="$NVCC_FLAGS"
    export CUDAHOSTCXX="g++-14"

    cd "${_pkgname}-${pkgver}"

    cmake -H. -Bbuild \
        -DCMAKE_C_FLAGS:STRING="${CFLAGS} -O3 -march=native" \
        -DCMAKE_CXX_FLAGS:STRING="${CXXFLAGS} -O3 -march=native" \
        -DCMAKE_EXE_LINKER_FLAGS:STRING="${LDFLAGS}" \
        -DCMAKE_INSTALL_PREFIX=/usr \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_CXX_STANDARD=17 \
        -DCMAKE_CUDA_STANDARD=17 \
        -DUSE_OPENMP=ON \
        -DUSE_CUDA=ON \
        -DUSE_MPI=ON \
        -DBUILD_CLI=ON \
        -DCUDA_ARCHITECTURES=89 \
        -DCUDA_NVCC_FLAGS="$NVCC_FLAGS" \
        -DCUDA_HOST_COMPILER=g++-14 \
        -DGPU_COMPUTE_VER=89 \

    cmake --build build --parallel $(nproc)
}

package_lightgbm-cuda-rtx5090() {
    cd "${_pkgname}-${pkgver}"
    cmake --build build --parallel $(nproc) -- DESTDIR="${pkgdir}" install
    install -Dm644 LICENSE -t "${pkgdir}/usr/share/licenses/${pkgname}"
}

package_python-lightgbm-cuda-rtx5090() {
    depends=('lightgbm-cuda-rtx5090' 'python-numpy' 'python-scipy')
    optdepends=('python-dask' 'python-matplotlib' 'python-pandas' 'python-pyarrow' 'python-scikit-learn')
    arch=('x86_64')
    
    mkdir -p "${srcdir}/lightgbm-python"
    cp -r "${_pkgname}-${pkgver}/python-package" "${srcdir}/lightgbm-python/"
    cp -r "${_pkgname}-${pkgver}/CMakeLists.txt" "${srcdir}/lightgbm-python/"
    cp -r "${_pkgname}-${pkgver}/include" "${srcdir}/lightgbm-python/"
    cp -r "${_pkgname}-${pkgver}/src" "${srcdir}/lightgbm-python/"
    cp -r "${_pkgname}-${pkgver}/swig" "${srcdir}/lightgbm-python/"
    cp -r "${_pkgname}-${pkgver}/cmake" "${srcdir}/lightgbm-python/"
    cp -r "${_pkgname}-${pkgver}/external_libs" "${srcdir}/lightgbm-python/"
    
    cp "${_pkgname}-${pkgver}/LICENSE" "${srcdir}/lightgbm-python/python-package/"

    cd "${srcdir}/lightgbm-python/python-package"

    # RTX 5090 optimized Python build with GCC 14 compatibility
    export CC="gcc-14" CXX="g++-14"
    export CUDAHOSTCXX="g++-14"
    export NVCC_FLAGS="-O3 --use_fast_math -Xptxas -O3 -gencode arch=compute_89,code=sm_89 -ccbin=g++-14 -std=c++17"
    export CUDA_NVCC_FLAGS="$NVCC_FLAGS"

    /usr/bin/python -m build --wheel --no-isolation \
            --config-setting=cmake.define.USE_CUDA=ON \
            --config-setting=cmake.define.USE_MPI=ON \
            --config-setting=cmake.define.__BUILD_FOR_PYTHON=ON \
            --config-setting=cmake.define.CUDA_ARCHITECTURES=89 \
            --config-setting=cmake.define.CUDA_NVCC_FLAGS="$NVCC_FLAGS" \
            --config-setting=cmake.define.CUDA_HOST_COMPILER=g++-14 \
            --config-setting=cmake.define.CMAKE_CXX_STANDARD=17 \
            --config-setting=cmake.define.CMAKE_CUDA_STANDARD=17 \
            --config-setting=cmake.define.GPU_COMPUTE_VER=89 \
            --config-setting=cmake.source-dir=..
    
    /usr/bin/python -m installer --destdir="$pkgdir" dist/*.whl
    install -Dm644 LICENSE -t "${pkgdir}/usr/share/licenses/${pkgname}"
    rm -rf "${srcdir}/lightgbm-python"
}
