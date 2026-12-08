Required Installations:
    ansible-galaxy role install geerlingguy.docker
    ansible-galaxy collection install community.docker

How to build/run Docker:
docker build -t url-shortener .
docker run -d --name url-shortener -p 3000:3000 url-shortener

How to run Ansible playbook:
ansible-playbook -i inventory.ini deploy.yml

how to run curl test:
curl -i http://localhost:3000/51deb9

AI Usage Acknowledgement:

Gemini was used to structure the deploy.yml Ansible playbook and to troubleshoot/verify SSH command outputs, authentication, inventory syntax issues during deployment to ansible-worker.