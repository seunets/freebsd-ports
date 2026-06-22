PORTNAME=	temporal-ui-server
DISTVERSIONPREFIX=	v
DISTVERSION=	2.51.0
CATEGORIES=	devel

MAINTAINER=	alexander.girald@icloud.com
COMMENT=	Temporal Web UI Server
WWW=		https://github.com/temporalio/ui-server

LICENSE=	MIT
LICENSE_FILE=	${WRKSRC}/LICENSE

USES=		go:1.26,modules
GO_MODULE=	github.com/temporalio/ui-server/v2
GO_TARGET=	./cmd/server:temporal-ui-server

USE_RC_SUBR=	temporal_ui

post-extract:
	@${RM} -r ${WRKSRC}/vendor

post-install:
	@${MKDIR} ${STAGEDIR}${ETCDIR}
	@(cd ${WRKSRC}/config && ${COPYTREE_SHARE} . ${STAGEDIR}${ETCDIR})
	@${FIND} ${STAGEDIR}${ETCDIR} -type f -name "*.sh" -exec ${CHMOD} +x {} \;
	@${FIND} ${STAGEDIR}${ETCDIR} -type f -exec ${MV} {} {}.sample \;

.include <bsd.port.mk>
