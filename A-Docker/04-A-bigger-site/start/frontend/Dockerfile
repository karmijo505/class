FROM node:alpine

ENV NODE_ENV=production
ENV PORT=3000


# TODO: add the Docker commands to do these steps:

# at build time:
# set the current directory to `/app` or any convinient name
WORKDIR /app
# copy the manifest file: package.json into this directory
COPY package.json /app
# from a shell, run `npm install`
RUN npm install
# copy the content into place
COPY . .
# let traffic flow in on port 3000
ENV PORT=3000
# set the environment variable `BACKEND` to `http://backend:5000`
ENV BACKEND=http://backend:5000

# as the container starts:
# `npm start`
CMD ["npm", "start"]
