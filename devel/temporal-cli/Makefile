PORTNAME=	temporal-cli
DISTVERSIONPREFIX=	v
DISTVERSION=	1.7.2
CATEGORIES=	devel
MASTER_SITES=	https://itframework.llc/FreeBSD/distfiles/:vendor
DISTFILES=	temporal-cli-v1.7.2-vendor.tar.gz:vendor

MAINTAINER=	alexander.girald@icloud.com
COMMENT=	CLI for running Temporal Server and interacting with Workflows
WWW=		https://github.com/temporalio/cli

LICENSE=	MIT
LICENSE_FILE=	${WRKSRC}/LICENSE

USES=		go:1.26

USE_GITHUB=	yes
GH_ACCOUNT=	temporalio
GH_PROJECT=	cli

GO_TARGET=	./cmd/temporal
GO_BUILDFLAGS=	-ldflags "-s -w -X github.com/temporalio/cli/internal/temporalcli.Version=${DISTVERSION}" -mod=vendor

PLIST_FILES=	bin/temporal

post-extract:
	@${MV} ${WRKDIR}/vendor ${WRKSRC}/

do-build:
	@cd ${WRKSRC} && ${SETENV} ${MAKE_ENV} ${GO_ENV} GO111MODULE=on ${GO_CMD} build \
		${GO_BUILDFLAGS} -o ${WRKDIR}/bin/temporal ${GO_TARGET}

do-install:
	${INSTALL_PROGRAM} ${WRKDIR}/bin/temporal ${STAGEDIR}${PREFIX}/bin/temporal

.include <bsd.port.mk>
