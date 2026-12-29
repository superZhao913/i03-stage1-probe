# "feature-branch" build: a DIFFERENT RUN so its cache entries have different LLB keys than main-ctx
FROM alpine@sha256:bc21487101ae47172509130ee1092cc273a831968d64b617776d1f69c81e42ab
RUN mkdir -p /app && printf '#!/bin/sh\necho BRANCH-MARKER\n' > /app/bin && chmod +x /app/bin
CMD ["/app/bin"]
