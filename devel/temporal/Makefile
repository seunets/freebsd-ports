PORTNAME=	temporal
DISTVERSIONPREFIX=	v
DISTVERSION=	1.31.1
CATEGORIES=	devel

MAINTAINER=	alexander.girald@icloud.com
COMMENT=	Microservice orchestration platform for scalable applications
WWW=		https://github.com/temporalio/temporal

LICENSE=	MIT
LICENSE_FILE=	${WRKSRC}/LICENSE

USES=		go:1.26,modules
GO_MODULE=	github.com/temporalio/temporal
GO_TARGET=	./cmd/server:temporal-server

USE_RC_SUBR=	temporal
USERS=		temporal
GROUPS=		temporal

post-patch:
	@${REINPLACE_CMD} -e 's|%%ETCDIR%%|${ETCDIR}|g' \
		${WRKSRC}/config/development-sqlite-file.yaml

post-install:
	@${MKDIR} ${STAGEDIR}/var/db/temporal
	@${MKDIR} ${STAGEDIR}${ETCDIR}
	@${RM} ${WRKSRC}/config/*.bak ${WRKSRC}/config/*.orig
	@(cd ${WRKSRC}/config && ${COPYTREE_SHARE} . ${STAGEDIR}${ETCDIR})
	@${FIND} ${STAGEDIR}${ETCDIR} -type f -name "*.sh" -exec ${CHMOD} +x {} \;
	@${FIND} ${STAGEDIR}${ETCDIR} -type f -exec ${MV} {} {}.sample \;

.include <bsd.port.mk>
